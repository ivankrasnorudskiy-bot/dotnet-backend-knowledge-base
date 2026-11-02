#officer

## Три стратегии загрузки

EF Core умеет загружать navigation properties тремя способами:

| Стратегия | Когда выполняется запрос | Плюс | Главный риск |
|---|---|---|---|
| Eager loading | Сразу с основным сценарием | Явно видно, что требуется | Большой JOIN и лишние данные |
| Explicit loading | По явной команде после загрузки entity | Условная дозагрузка | Дополнительный roundtrip |
| Lazy loading | При обращении к navigation | Мало кода | Скрытые запросы и N+1 |

Для API и серверного кода безопасный default — явный запрос с проекцией или eager loading. Lazy loading применяют только когда цена скрытого I/O понятна и контролируется.

## Eager loading: `Include`

```csharp
var orders = await db.Orders
    .Include(x => x.Customer)
    .Include(x => x.Items)
        .ThenInclude(x => x.Product)
    .Where(x => x.CreatedAt >= from)
    .ToListAsync(cancellationToken);
```

`Include` нужен, когда приложению действительно требуется entity graph, например для изменения агрегата. Для read-model чаще лучше сразу выбрать DTO:

```csharp
var orders = await db.Orders
    .AsNoTracking()
    .Where(x => x.CreatedAt >= from)
    .Select(x => new OrderListItem(
        x.Id,
        x.Number,
        x.Customer.Name,
        x.Items.Sum(i => i.Price * i.Quantity)))
    .ToListAsync(cancellationToken);
```

Проекция:

- читает только нужные столбцы;
- не требует материализовать весь граф entities;
- переносит фильтрацию и агрегаты в БД;
- уменьшает риск циклов сериализации.

`Include` обычно игнорируется, если финальная проекция не содержит загружаемую entity/navigation: форму результата определяет `Select`.

## Filtered Include

Можно ограничить коллекцию:

```csharp
var order = await db.Orders
    .Include(x => x.Items
        .Where(i => !i.IsCancelled)
        .OrderByDescending(i => i.CreatedAt)
        .Take(20))
    .SingleAsync(x => x.Id == id);
```

В tracking context navigation fixup может добавить ранее загруженные элементы, которые не соответствуют фильтру. Для предсказуемого read-only результата используют короткий context, `AsNoTracking` или DTO-проекцию.

## Explicit loading

```csharp
var order = await db.Orders.SingleAsync(x => x.Id == id);

if (needItems)
{
    await db.Entry(order)
        .Collection(x => x.Items)
        .Query()
        .Where(x => !x.IsCancelled)
        .LoadAsync(cancellationToken);
}
```

Подходит, когда необходимость связи определяется после загрузки root. Не стоит вызывать explicit loading в цикле по множеству сущностей — это превращается в N+1.

## Lazy loading

Lazy loading через proxies обычно требует `virtual` navigation и настройки proxies. Запрос выполняется при первом обращении:

```csharp
foreach (var order in orders)
{
    Console.WriteLine(order.Customer.Name); // потенциальный запрос для каждого order
}
```

Риски:

- I/O скрыт за обычным property access;
- N+1 появляется незаметно;
- сериализатор может обойти navigation graph и вызвать множество запросов;
- обращение после dispose context завершится ошибкой или незагруженными данными;
- время ответа зависит от числа элементов.

На собеседовании хороший ответ — не «lazy loading всегда зло», а «он делает I/O неявным, поэтому в API я обычно предпочитаю явную форму запроса».

## N+1

Сценарий:

```text
1 запрос: загрузить 100 заказов
+ 100 запросов: для каждого загрузить Customer или Items
= 101 roundtrip
```

Типичный плохой код:

```csharp
var orders = await db.Orders.ToListAsync();

foreach (var order in orders)
{
    await db.Entry(order).Collection(x => x.Items).LoadAsync();
}
```

Варианты решения:

1. DTO-проекция одним осмысленным запросом.
2. `Include`, если нужен entity graph.
3. Явная batch-загрузка по набору ключей и сборка результата в памяти.
4. DataLoader/batching в GraphQL-подобных сценариях.

Проверяют N+1 не глазами по LINQ, а по логам SQL и числу команд на один use case.

## Cartesian explosion

Два `Include` коллекций одного уровня могут перемножить строки:

```csharp
var blogs = await db.Blogs
    .Include(x => x.Posts)
    .Include(x => x.Contributors)
    .ToListAsync();
```

Если у блога 10 posts и 10 contributors, SQL может вернуть 100 строк для одного blog. Данные root повторяются в каждой строке.

### `AsSplitQuery`

```csharp
var blogs = await db.Blogs
    .Include(x => x.Posts)
    .Include(x => x.Contributors)
    .AsSplitQuery()
    .ToListAsync();
```

EF делает несколько SQL-запросов и собирает граф. Это уменьшает cross product, но имеет цену:

- несколько roundtrip;
- между запросами данные могут измениться;
- промежуточные результаты могут буферизоваться;
- reference navigations могут повторяться в каждом split query.

`AsSplitQuery` — не универсальный флаг производительности. Выбор делают по объёму данных, latency и требованиям к согласованности.

`AsSingleQuery` явно оставляет один SQL-запрос. Он выгоден для небольших графов и когда критичен согласованный snapshot одного statement.

## Дублирование больших столбцов

Даже один `Include` коллекции повторяет столбцы principal для каждой дочерней строки. Если у root есть большой `byte[]`, JSON или длинный текст, трафик резко растёт.

Решение — не читать большой столбец в этом use case:

```csharp
var blogs = await db.Blogs
    .Select(x => new
    {
        x.Id,
        x.Name,
        Posts = x.Posts.Select(p => new { p.Id, p.Title })
    })
    .ToListAsync();
```

## Автоматический `Include`

`AutoInclude` полезен для navigation, которая нужна почти всегда, но делает стоимость запроса менее очевидной. При неожиданно тяжёлом SQL нужно проверить model configuration и при необходимости использовать `IgnoreAutoIncludes()` для конкретной read-model.

## Как выбрать стратегию

```text
Нужен DTO/read-model?
  → Select нужных полей

Нужно изменить агрегат?
  → Include только его обязательных частей

Коллекция нужна условно для одной entity?
  → Explicit loading

Несколько больших sibling collections?
  → сравнить projection / split query / отдельные запросы

Количество запросов зависит от числа строк?
  → вероятен N+1
```

## Что спрашивают на собеседовании

**Чем N+1 отличается от split query?** N+1 делает число запросов зависимым от числа сущностей. Split query делает заранее известное число запросов по числу включённых коллекций.

**Почему не добавить `Include` везде?** Он загружает сущности и может породить тяжёлые JOIN, cross product и дублирование столбцов. Для чтения DTO-проекция обычно точнее.

**Что лучше: `AsSingleQuery` или `AsSplitQuery`?** Зависит от cardinality, latency и требований к согласованности; нужно смотреть SQL и объём результата.

## Короткий ответ

> Связи можно загрузить eager, explicit или lazy. В API я предпочитаю явную проекцию, а `Include` оставляю для графа сущностей, который действительно нужен. N+1 диагностирую по количеству SQL-команд. Несколько sibling collections могут дать cartesian explosion; `AsSplitQuery` уменьшает перемножение строк, но добавляет roundtrip и может читать данные в разные моменты.

## Источники

- [Loading related data](https://learn.microsoft.com/ef/core/querying/related-data/)
- [Single and split queries](https://learn.microsoft.com/ef/core/querying/single-split-queries)
- [Efficient querying](https://learn.microsoft.com/ef/core/performance/efficient-querying)
