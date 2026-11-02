#officer

## Что делает EF Core

EF Core связывает объектную модель приложения с моделью хранения. Основные задачи:

- строит модель отображения классов, свойств и связей на таблицы и столбцы;
- принимает LINQ как дерево выражений и переводит поддерживаемую часть в SQL;
- материализует строки результата в .NET-объекты;
- отслеживает состояния загруженных сущностей;
- формирует `INSERT`, `UPDATE` и `DELETE` при `SaveChanges`;
- управляет транзакцией одного `SaveChanges` и поддерживает optimistic concurrency.

ORM не гарантирует хороший запрос автоматически. LINQ может породить лишние `JOIN`, множество roundtrip, чтение ненужных столбцов или запрос, который не использует индекс.

## `DbContext` — короткий Unit of Work

`DbContext` хранит модель EF, соединение с провайдером, `ChangeTracker` и набор отслеживаемых объектов. Его нормальная граница — один use case:

```csharp
public async Task RenameCustomer(Guid id, string name, CancellationToken cancellationToken)
{
    await using var db = await dbContextFactory.CreateDbContextAsync(cancellationToken);

    var customer = await db.Customers
        .SingleAsync(x => x.Id == id, cancellationToken);

    customer.Rename(name);
    await db.SaveChangesAsync(cancellationToken);
}
```

Жизненный цикл:

```text
создать context
  → выполнить запросы
  → изменить отслеживаемые сущности
  → SaveChanges
  → dispose
```

### Правила жизненного цикла

- В ASP.NET Core `AddDbContext` обычно регистрирует context как `Scoped`: один экземпляр на request scope.
- `DbContext` **не потокобезопасен**. Нельзя одновременно запускать через один экземпляр несколько запросов или использовать его из параллельных задач.
- Асинхронную операцию EF нужно сразу `await`-ить до следующей операции на том же context.
- Context не должен жить как singleton и не должен храниться в статическом поле.
- Для background jobs, parallel workers и нескольких Unit of Work внутри одного scope используют `IDbContextFactory<TContext>` и отдельный context на операцию.
- `DbContext` не держит соединение постоянно открытым: обычно провайдер открывает его перед операцией и возвращает в connection pool после неё.

## `DbSet<T>` и запрос

`DbSet<T>` — вход в запросы и изменение сущностей данного типа, но не буквальная коллекция всех строк таблицы.

```csharp
IQueryable<Order> query = db.Orders
    .Where(x => x.Status == OrderStatus.Paid);

// SQL ещё не выполнен.
var orders = await query.ToListAsync(cancellationToken);
```

До терминальной операции (`ToListAsync`, `SingleAsync`, `AnyAsync`, `CountAsync`, `FirstAsync`) запрос только строится. Провайдер получает дерево выражений целиком и пытается перевести его в SQL.

Опасная граница:

```csharp
var orders = db.Orders
    .AsEnumerable()                 // дальше LINQ to Objects
    .Where(x => ExpensiveCheck(x)); // фильтрация уже в памяти
```

После `AsEnumerable`, `ToList` или другой материализации EF больше не может перенести последующие операции в БД.

## Tracking и `AsNoTracking`

По умолчанию запрос сущностей tracking:

```csharp
var order = await db.Orders.SingleAsync(x => x.Id == id);
order.MarkPaid();
await db.SaveChangesAsync();
```

Context хранит ссылку на объект, исходные значения и состояние. Это позволяет обнаружить изменения, настроить связи и записать только изменённые свойства.

Для read-only запроса tracking обычно не нужен:

```csharp
var dto = await db.Orders
    .AsNoTracking()
    .Where(x => x.Id == id)
    .Select(x => new OrderDto(x.Id, x.Number, x.Total))
    .SingleAsync();
```

`AsNoTracking` уменьшает работу `ChangeTracker`, но не является автоматическим ускорителем любого запроса. Tracking может быть полезен, если одни и те же сущности встречаются в результате много раз: context выполняет identity resolution и возвращает один экземпляр на ключ.

Если изменения не нужны, но нужна дедупликация экземпляров внутри результата, существует `AsNoTrackingWithIdentityResolution()`.

Подробнее: [[Change Tracker и состояния сущностей EF Core]].

## Что происходит в `SaveChanges`

Упрощённо:

1. EF обнаруживает изменения отслеживаемых сущностей.
2. Определяет порядок команд с учётом внешних ключей.
3. Формирует параметризованные команды.
4. Объединяет поддерживаемые команды в batches.
5. Выполняет их в транзакции, если провайдер поддерживает транзакции и это требуется.
6. Обновляет generated keys, concurrency tokens и состояния entries.

Один вызов `SaveChanges` для реляционного провайдера обычно атомарен. Два отдельных вызова — две отдельные транзакции, если их явно не объединить.

## EF Core и Dapper

| Критерий | EF Core | Dapper |
|---|---|---|
| Запросы | LINQ и SQL | SQL задаёт разработчик |
| Change tracking | Есть | Нет |
| Граф объектов | Умеет отслеживать и сохранять | Собирается вручную |
| Миграции и модель | Встроены | Обычно отдельный инструмент |
| Контроль SQL | Косвенный, но есть raw SQL | Прямой |
| Типичный сценарий | CRUD, агрегаты, сложное изменение графа | Точные read-модели, отчёты, hot path |

Выбор не обязан быть взаимоисключающим. В одной системе EF Core может обслуживать транзакционную модель, а Dapper — несколько тяжёлых read-only запросов. Сначала измеряют SQL, roundtrip и план, а не заменяют ORM «на всякий случай».

## Частые ошибки в понимании

**«`DbContext` — это соединение с БД».** Нет. Context координирует работу, а соединение обычно открывается только на время команды.

**«`AsNoTracking` всегда быстрее».** Обычно выгодно для read-only, но цена зависит от формы результата и повторов сущностей.

**«LINQ выполняется в C#».** До материализации `IQueryable` описывает запрос, который выполняет провайдер БД.

**«`SaveChanges` отправляет всю сущность».** Для обычной tracked-сущности EF знает изменённые свойства. Но грубый `Update(detachedEntity)` часто помечает весь граф как изменённый.

**«Асинхронный EF позволяет параллельно использовать один context».** Нет. Async освобождает поток во время I/O, но не делает `DbContext` потокобезопасным.

## Короткий ответ на собеседовании

> EF Core — ORM и Unit of Work поверх провайдера БД. LINQ строит `IQueryable`, провайдер переводит его в SQL, а `DbContext` материализует и при необходимости отслеживает сущности. Context должен быть короткоживущим и не использоваться параллельно. Для read-only я предпочитаю проекцию и `AsNoTracking`, для изменений — tracking и один осмысленный `SaveChanges`. Производительность проверяю по SQL, количеству roundtrip и плану БД.

## Источники

- [DbContext lifetime and configuration](https://learn.microsoft.com/ef/core/dbcontext-configuration/)
- [Tracking and no-tracking queries](https://learn.microsoft.com/ef/core/querying/tracking)
- [Saving data](https://learn.microsoft.com/ef/core/saving/)
