#officer

## Зачем нужен `ChangeTracker`

`ChangeTracker` хранит карту отслеживаемых сущностей и информацию, необходимую для `SaveChanges`:

- ключ и текущий `EntityState`;
- исходные и текущие значения свойств;
- изменённые свойства;
- связи между сущностями;
- один экземпляр сущности на ключ внутри context — identity map.

Он нужен не каждому запросу. Для DTO и read-only списков обычно выгоднее сразу делать проекцию и `AsNoTracking`.

## Состояния сущности

| Состояние | Что означает | Действие при `SaveChanges` |
|---|---|---|
| `Detached` | Context не знает объект | Ничего |
| `Unchanged` | Сущность отслеживается, изменений нет | Ничего |
| `Added` | Новая сущность | `INSERT` |
| `Modified` | Есть изменённые свойства | `UPDATE` |
| `Deleted` | Сущность удалена | `DELETE` |

Посмотреть состояние:

```csharp
var entry = db.Entry(order);
Console.WriteLine(entry.State);

foreach (var property in entry.Properties.Where(x => x.IsModified))
{
    Console.WriteLine($"{property.Metadata.Name}: {property.OriginalValue} -> {property.CurrentValue}");
}
```

## Как объект становится tracked

- Возвращается tracking-запросом.
- Передаётся в `Add`, `Attach`, `Update` или `Remove`.
- Достигается через граф объекта, который EF начинает отслеживать.
- Уже находился в context и был найден через identity map.

Основные различия:

```csharp
db.Add(order);       // Added, граф анализируется как новый
db.Attach(order);    // обычно Unchanged
db.Update(order);    // обычно Modified для сущности и частей графа
db.Remove(order);    // Deleted
```

`Update` — не универсальный способ «сохранить DTO». Для detached-графа он может породить широкие `UPDATE`, попытаться изменить дочерние сущности и затереть поля, которых не было в запросе.

## Как обнаруживаются изменения

Обычная модель — snapshot change tracking:

1. При загрузке EF запоминает исходные значения.
2. Приложение меняет свойства обычными C#-операциями.
3. Перед сохранением `DetectChanges` сравнивает текущие значения с исходными.
4. Изменённые свойства помечаются `IsModified`.

```csharp
var order = await db.Orders.SingleAsync(x => x.Id == id);
order.Comment = "Call before delivery";

// При SaveChanges EF обнаружит изменение Comment.
await db.SaveChangesAsync();
```

В типичном приложении вручную вызывать `DetectChanges` не нужно. Отключать `AutoDetectChangesEnabled` имеет смысл только после измерений в больших циклах импорта и с аккуратным восстановлением настройки.

## Identity resolution и navigation fixup

Если context уже отслеживает `Customer` с ключом `42`, следующий tracking-запрос с тем же ключом вернёт тот же .NET-экземпляр. Это identity resolution.

Navigation fixup связывает уже загруженные сущности:

```text
сначала загружен Customer(42)
потом загружен Order(CustomerId = 42)
→ EF заполнит Order.Customer и добавит Order в Customer.Orders
```

Следствие: результат tracking-запроса зависит не только от SQL, но и от того, что уже загружено в context. Особенно осторожно используют filtered `Include` в долгоживущем context: ранее загруженные сущности могут появиться в навигации из-за fixup.

## Tracking, no-tracking и identity resolution

```csharp
var tracked = db.Orders.AsTracking();

var readOnly = db.Orders.AsNoTracking();

var readOnlyWithDeduplication = db.Orders
    .AsNoTrackingWithIdentityResolution();
```

| Режим | ChangeTracker context | Дедупликация по ключу | Можно изменить и вызвать `SaveChanges` |
|---|---|---|---|
| Tracking | Да | Да | Да |
| `AsNoTracking` | Нет | Нет | Нет, пока явно не attach |
| `AsNoTrackingWithIdentityResolution` | Нет | Да, внутри результата | Нет, пока явно не attach |

## Обновление detached-сущности

Плохой универсальный вариант:

```csharp
db.Update(dto.ToEntity());
await db.SaveChangesAsync();
```

Проблемы:

- клиент может затереть поля, которые не редактировал;
- весь граф может стать `Modified`;
- легко получить `The instance of entity type cannot be tracked...`, если объект с тем же ключом уже загружен;
- правила конкурентности и авторизации становятся неявными.

Надёжнее загрузить текущую сущность и применить разрешённые изменения:

```csharp
var order = await db.Orders.SingleAsync(x => x.Id == command.Id);

order.ChangeDeliveryAddress(command.Address);
order.ChangeComment(command.Comment);

await db.SaveChangesAsync();
```

Если загрузка действительно не нужна, можно attach-нуть stub и явно отметить свойства:

```csharp
var order = new Order { Id = command.Id };
db.Attach(order);

order.Comment = command.Comment;
db.Entry(order).Property(x => x.Comment).IsModified = true;

await db.SaveChangesAsync();
```

Этот вариант требует осторожности: доменные проверки, существование строки и concurrency нужно обработать отдельно.

## Два экземпляра с одним ключом

Ошибка:

```text
The instance of entity type 'Order' cannot be tracked because another instance
with the same key value is already being tracked.
```

Типичные причины:

- сущность сначала загрузили, затем создали новую из DTO и вызвали `Update`;
- один граф пришёл из кэша, другой — из БД;
- context живёт слишком долго;
- mapper создаёт новые дочерние сущности вместо изменения отслеживаемых.

Решение — иметь один экземпляр на ключ внутри Unit of Work: изменить уже загруженный объект, использовать no-tracking для чтения либо начать новый короткий context.

## Большой `ChangeTracker`

Долгоживущий context постепенно накапливает сущности. Симптомы:

- растёт память;
- `DetectChanges` и `SaveChanges` становятся медленнее;
- запросы неожиданно получают старые значения из identity map;
- появляются конфликты экземпляров.

Основное решение — короткий `DbContext`. В пакетной обработке после завершённого batch можно использовать новый context или, если это оправдано, `ChangeTracker.Clear()`.

## Что спрашивают на собеседовании

**Почему `AsNoTracking` нельзя использовать везде?** Потому что сущности не попадут в context, изменения не сохранятся автоматически и не будет обычной identity resolution.

**Чем `Attach` отличается от `Update`?** `Attach` начинает отслеживание как `Unchanged`; `Update` помечает объект или граф как изменённый. Конкретное состояние зависит от ключей и графа.

**Почему EF обновляет не те данные?** Часто из-за `Update` detached-графа, долгоживущего context, navigation fixup или неверно отмеченных `IsModified`.

**Как EF понимает, что свойство изменилось?** Обычно сравнивает текущие значения со snapshot исходных значений во время `DetectChanges`.

## Короткий ответ

> Change Tracker — identity map и Unit of Work внутри `DbContext`. Он хранит состояние сущностей, исходные значения и изменённые свойства, связывает навигации и формирует изменения для `SaveChanges`. Для команд я загружаю и меняю tracked-агрегат; для read-only делаю DTO-проекцию с `AsNoTracking`. Context держу коротким, потому что он не потокобезопасен и его tracker со временем разрастается.

## Источники

- [Change tracking overview](https://learn.microsoft.com/ef/core/change-tracking/)
- [Tracking and no-tracking queries](https://learn.microsoft.com/ef/core/querying/tracking)
