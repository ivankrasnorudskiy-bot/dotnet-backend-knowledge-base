#officer

## Порядок оптимизации

EF Core редко является единственной причиной медленного запроса. Рабочий порядок:

1. Зафиксировать медленный use case и объём данных.
2. Посчитать SQL-команды и roundtrip.
3. Посмотреть сгенерированный SQL и параметры.
4. Выполнить `EXPLAIN` / actual execution plan в БД.
5. Проверить cardinality, индексы, сортировки и объём передаваемых данных.
6. Только затем менять LINQ, loading strategy, tracking или механизм записи.

## Как увидеть запрос

```csharp
var query = db.Orders
    .TagWith("Orders/GetPage")
    .Where(x => x.Status == OrderStatus.Paid)
    .OrderByDescending(x => x.CreatedAt)
    .Take(50);

Console.WriteLine(query.ToQueryString());
```

`ToQueryString()` полезен для формы SQL, но не заменяет реальные логи времени, параметров и план выполнения.

В production обычно используют `Microsoft.Extensions.Logging`, telemetry и slow-query logs. `EnableSensitiveDataLogging` может раскрыть персональные данные и секреты, поэтому его нельзя бездумно включать в production.

## Проекция вместо полной entity

Плохо для списка:

```csharp
var orders = await db.Orders
    .Include(x => x.Customer)
    .Include(x => x.Items)
    .ToListAsync();
```

Если нужны четыре поля:

```csharp
var orders = await db.Orders
    .AsNoTracking()
    .OrderByDescending(x => x.CreatedAt)
    .Select(x => new OrderListItem(
        x.Id,
        x.Number,
        x.Customer.Name,
        x.Items.Sum(i => i.Price * i.Quantity)))
    .Take(50)
    .ToListAsync();
```

Проекция уменьшает:

- число столбцов и переданный трафик;
- materialization;
- память;
- работу Change Tracker;
- риск сериализации entity graph.

## Фильтровать до материализации

Плохо:

```csharp
var orders = await db.Orders.ToListAsync();
var paid = orders.Where(x => x.Status == OrderStatus.Paid);
```

Хорошо:

```csharp
var paid = await db.Orders
    .Where(x => x.Status == OrderStatus.Paid)
    .ToListAsync();
```

`ToList`, `AsEnumerable` и пользовательский метод могут перенести оставшуюся часть обработки в память. Если выражение не переводится в SQL, лучше переписать его, вычислить параметр заранее или осознанно разделить server/client processing после сильного ограничения результата.

## `AsNoTracking`

Для read-only entity query:

```csharp
var customer = await db.Customers
    .AsNoTracking()
    .SingleAsync(x => x.Id == id);
```

Но проекция scalar/DTO уже обычно не требует отслеживать entity. Не нужно добавлять `AsNoTracking` как ритуал к каждому `Select`, важнее понимать форму результата.

## Ограничивать результат

Нельзя возвращать «все записи», надеясь, что данных пока мало:

```csharp
var page = await db.Orders
    .AsNoTracking()
    .OrderByDescending(x => x.CreatedAt)
    .ThenByDescending(x => x.Id)
    .Take(100)
    .ToListAsync();
```

Сортировка должна быть детерминированной. Один `OrderBy(CreatedAt)` недостаточен, если значения повторяются.

## Offset и keyset pagination

Offset pagination:

```csharp
.OrderByDescending(x => x.CreatedAt)
.Skip(page * size)
.Take(size)
```

Проста и позволяет перейти на произвольную страницу, но большой `Skip` заставляет БД пройти и отбросить много строк. При конкурентных вставках страницы могут сдвигаться.

Keyset pagination:

```csharp
.Where(x => x.CreatedAt < cursorCreatedAt
    || x.CreatedAt == cursorCreatedAt && x.Id < cursorId)
.OrderByDescending(x => x.CreatedAt)
.ThenByDescending(x => x.Id)
.Take(size)
```

Она стабильнее и обычно быстрее для следующей страницы, если есть подходящий составной индекс. Цена — нельзя напрямую перейти на страницу 137.

## Индексы и SARGability

EF не исправит отсутствие индекса. Индекс проектируют под реальные `WHERE`, `JOIN` и `ORDER BY`.

Плохо для обычного индекса по `CreatedAt`:

```csharp
.Where(x => x.CreatedAt.Date == day)
```

Часто лучше диапазон:

```csharp
.Where(x => x.CreatedAt >= day && x.CreatedAt < nextDay)
```

Функция над колонкой, leading wildcard (`Contains` → `%text%`) или несовпадающий тип могут сделать условие non-sargable. Точный ответ даёт execution plan конкретной БД.

## `Any` вместо `Count`

Если нужен только факт существования:

```csharp
var exists = await db.Orders.AnyAsync(x => x.Number == number);
```

`CountAsync() > 0` просит посчитать все совпадения, хотя бизнес-вопрос — «существует ли хотя бы одно».

## Массовые изменения

Плохо:

```csharp
var expired = await db.Sessions
    .Where(x => x.ExpiresAt < now)
    .ToListAsync();

db.Sessions.RemoveRange(expired);
await db.SaveChangesAsync();
```

Для set-based операции:

```csharp
await db.Sessions
    .Where(x => x.ExpiresAt < now)
    .ExecuteDeleteAsync();
```

Или:

```csharp
await db.Employees
    .Where(x => x.DepartmentId == departmentId)
    .ExecuteUpdateAsync(setters => setters
        .SetProperty(x => x.IsActive, false));
```

`ExecuteUpdate` и `ExecuteDelete` выполняются сразу и обходят Change Tracker. Они не синхронизируют уже tracked instances и не применяют автоматически обычный concurrency token из `SaveChanges`; необходимые условия добавляют в `Where` самостоятельно.

## Compiled queries

EF уже кэширует перевод запросов одинаковой формы. `EF.CompileQuery` и `EF.CompileAsyncQuery` убирают часть lookup/compilation overhead, но помогают только hot path с очень частым одинаковым запросом.

```csharp
private static readonly Func<AppDbContext, Guid, Task<Customer?>> FindCustomer =
    EF.CompileAsyncQuery((AppDbContext db, Guid id) =>
        db.Customers.AsNoTracking().SingleOrDefault(x => x.Id == id));
```

Compiled query не исправит плохой индекс, N+1 или передачу миллиона строк. Применять после benchmark.

## DbContext pooling

`AddDbContextPool` переиспользует экземпляры context и уменьшает стоимость их инициализации. Это отдельный механизм от connection pooling.

Риски:

- instance state может протечь между requests;
- `OnConfiguring` выполняется не как настройка на каждый request;
- tenant id и другие scoped-данные требуют специальной factory;
- вручную изменённое состояние соединения нужно восстановить перед возвратом в pool.

Pooling — оптимизация после измерений, не базовая настройка корректности.

## Async и параллелизм

Async освобождает request thread во время database I/O, но не ускоряет сам SQL и не разрешает параллельно использовать один context.

Плохо:

```csharp
var ordersTask = db.Orders.ToListAsync();
var customersTask = db.Customers.ToListAsync();
await Task.WhenAll(ordersTask, customersTask);
```

Для реального параллелизма нужны разные `DbContext` instances, а польза должна превышать дополнительную нагрузку на БД и connection pool.

## Частые антипаттерны

- Repository возвращает `IEnumerable`, а фильтрация происходит в памяти.
- API возвращает `IQueryable`, и слой выше бесконтрольно меняет SQL.
- `Include` добавляется до выяснения нужной формы ответа.
- После каждого изменения вызывается отдельный `SaveChanges`.
- Для массовой операции загружаются тысячи сущностей в tracker.
- Compiled query и context pooling включаются раньше индексов и устранения roundtrip.
- Производительность оценивается на пустой локальной БД.

## Короткий ответ

> Я оптимизирую EF Core от БД наружу: считаю roundtrip, смотрю SQL, параметры и actual plan. Для чтения использую ограниченную DTO-проекцию и обычно no-tracking; для больших страниц — keyset pagination и индекс под фильтр с сортировкой. N+1, cartesian explosion и ранний `ToList` исправляю раньше compiled queries. Массовые update/delete делаю set-based, учитывая, что они обходят Change Tracker.

## Источники

- [Efficient querying](https://learn.microsoft.com/ef/core/performance/efficient-querying)
- [Advanced performance topics](https://learn.microsoft.com/ef/core/performance/advanced-performance-topics)
- [Logging and diagnostics](https://learn.microsoft.com/ef/core/logging-events-diagnostics/)
- [Query tags](https://learn.microsoft.com/ef/core/querying/tags)
- [ExecuteUpdate and ExecuteDelete](https://learn.microsoft.com/ef/core/saving/execute-insert-update-delete)
