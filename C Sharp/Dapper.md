#officer 

# Dapper

**Dapper** — micro-ORM для .NET поверх ADO.NET. Разработчик сам пишет SQL, а Dapper:

- передаёт параметры в команду;
- выполняет запрос через соединение с БД;
- читает результат;
- преобразует строки в объекты C#.

Dapper не строит полноценную объектную модель поверх БД. У него нет встроенных Change Tracker, LINQ-to-SQL, migrations, Identity Map и автоматического сохранения графа сущностей.

> [!summary] Короткий ответ на собеседовании
> Dapper — лёгкий object mapper поверх ADO.NET. SQL остаётся под контролем разработчика, а библиотека убирает ручную работу с командами, параметрами и `DataReader`. Он удобен для сложных запросов и read-моделей, но связи, транзакции, изменение сущностей и эволюцию схемы приложение организует самостоятельно.

## Ментальная модель

```text
SQL + параметры
→ DbConnection
→ команда выполняется в БД
→ DataReader читает строки
→ Dapper создаёт объекты C#
```

Основная работа по фильтрации, соединению, сортировке и агрегации выполняется в БД. Dapper не оптимизирует SQL и не выбирает индексы.

## Основные методы

| Метод                     | Для чего нужен                                        |
| ------------------------- | ----------------------------------------------------- |
| `Query<T>`                | Получить несколько строк и преобразовать их в `T`     |
| `QueryFirst<T>`           | Взять первую строку; ошибка, если строк нет           |
| `QueryFirstOrDefault<T>`  | Взять первую строку или вернуть значение по умолчанию |
| `QuerySingle<T>`          | Ожидается ровно одна строка                           |
| `QuerySingleOrDefault<T>` | Ожидается ноль или одна строка                        |
| `Execute`                 | Выполнить `INSERT`, `UPDATE`, `DELETE` или DDL        |
| `ExecuteScalar<T>`        | Получить одно скалярное значение                      |
| `QueryMultiple`           | Прочитать несколько result set за один roundtrip      |

У большинства методов есть асинхронные варианты: `QueryAsync`, `ExecuteAsync`, `QuerySingleAsync` и другие.

### Чтение данных

```csharp
const string sql = """
    SELECT id, number, total
    FROM orders
    WHERE customer_id = @CustomerId
    ORDER BY created_at DESC
    """;

var orders = await connection.QueryAsync<OrderDto>(
    sql,
    new { CustomerId = customerId });
```

Dapper сопоставит столбцы `id`, `number`, `total` со свойствами объекта без учёта регистра. Если имена отличаются, лучше задать алиасы явно:

```sql
SELECT
    order_id AS Id,
    order_number AS Number,
    total_amount AS Total
FROM orders;
```

### Изменение данных

```csharp
const string sql = """
    UPDATE orders
    SET status = @Status
    WHERE id = @Id
    """;

var affectedRows = await connection.ExecuteAsync(
    sql,
    new { Id = orderId, Status = "paid" });

if (affectedRows != 1)
{
    throw new InvalidOperationException("Заказ не найден или изменено несколько строк");
}
```

Возвращаемое значение `Execute` — количество затронутых строк. Его полезно проверять при обновлении одной конкретной записи.

## Параметры и SQL injection

Значения нужно передавать параметрами:

```csharp
var order = await connection.QuerySingleOrDefaultAsync<OrderDto>(
    "SELECT id, number FROM orders WHERE id = @Id",
    new { Id = orderId });
```

Нельзя вставлять пользовательские значения в SQL через интерполяцию:

```csharp
// Плохо: значение попало непосредственно в текст SQL.
var sql = $"SELECT * FROM users WHERE email = '{email}'";
```

Параметризация защищает значения, но не имена таблиц, столбцов и направление сортировки. Динамические идентификаторы нужно выбирать из заранее разрешённого списка.

### Коллекция для IN

```csharp
var orders = await connection.QueryAsync<OrderDto>(
    "SELECT id, number FROM orders WHERE id IN @Ids",
    new { Ids = orderIds });
```

Dapper развернёт коллекцию в набор параметров. Очень большой `IN` остаётся проблемой для БД: могут понадобиться временная таблица, table-valued parameter, bulk-загрузка или другой способ передачи набора.

### DynamicParameters

`DynamicParameters` нужен, когда параметры добавляются динамически или используются output-параметры хранимой процедуры.

```csharp
var parameters = new DynamicParameters();
parameters.Add("OrderId", orderId);
parameters.Add(
    "ResultCode",
    dbType: DbType.Int32,
    direction: ParameterDirection.Output);

await connection.ExecuteAsync(
    "process_order",
    parameters,
    commandType: CommandType.StoredProcedure);

var resultCode = parameters.Get<int>("ResultCode");
```

## Mapping связанных объектов

### Multi-mapping

Одна строка результата может быть разделена на несколько объектов:

```csharp
const string sql = """
    SELECT
        o.id AS Id,
        o.number,
        c.id AS Id,
        c.name
    FROM orders o
    JOIN customers c ON c.id = o.customer_id
    WHERE o.id = @Id
    """;

var order = connection.Query<Order, Customer, Order>(
    sql,
    (order, customer) =>
    {
        order.Customer = customer;
        return order;
    },
    new { Id = orderId },
    splitOn: "Id")
    .Single();
```

`splitOn` указывает столбец, с которого начинается следующий объект. Если оставить неправильное значение, поля могут попасть не в тот объект или остаться пустыми.

### One-to-many

JOIN возвращает одну строку на каждую пару «родитель — ребёнок». Поэтому заказ с пятью позициями появится в результате пять раз. Dapper не объединит такие строки автоматически.

Обычно используют словарь:

```csharp
var orders = new Dictionary<long, Order>();

connection.Query<Order, OrderItem, Order>(
    sql,
    (order, item) =>
    {
        if (!orders.TryGetValue(order.Id, out var current))
        {
            current = order;
            current.Items = [];
            orders.Add(current.Id, current);
        }

        if (item is not null)
        {
            current.Items.Add(item);
        }

        return current;
    },
    splitOn: "ItemId");

var result = orders.Values;
```

Для большого графа несколько простых запросов через `QueryMultiple` иногда понятнее одного огромного JOIN.

## Несколько result set

`QueryMultiple` позволяет получить связанные наборы одним обращением к БД:

```csharp
const string sql = """
    SELECT id, number, total
    FROM orders
    WHERE id = @Id;

    SELECT id, order_id, product_id, quantity
    FROM order_items
    WHERE order_id = @Id;
    """;

using var grid = await connection.QueryMultipleAsync(sql, new { Id = orderId });

var order = await grid.ReadSingleAsync<OrderDto>();
var items = (await grid.ReadAsync<OrderItemDto>()).AsList();
```

Порядок вызовов `Read` должен совпадать с порядком result set в SQL.

## Соединение и connection pool

Dapper использует обычное ADO.NET-соединение. Пул соединений реализует драйвер БД, например `Microsoft.Data.SqlClient` или `Npgsql`, а не Dapper.

Практическое правило:

```text
создать соединение
→ открыть как можно позже
→ выполнить короткую операцию
→ закрыть как можно раньше
→ физическое соединение вернётся в pool
```

```csharp
await using var connection = dataSource.CreateConnection();
await connection.OpenAsync(cancellationToken);

var order = await connection.QuerySingleAsync<OrderDto>(
    "SELECT id, number FROM orders WHERE id = @Id",
    new { Id = orderId });
```

Не нужно хранить одно открытое соединение в singleton-сервисе. Одновременные операции должны получать отдельные логические соединения из пула.

## Транзакции

Dapper не создаёт Unit of Work автоматически. Транзакцию нужно открыть и передать каждой команде:

```csharp
await using var connection = dataSource.CreateConnection();
await connection.OpenAsync(cancellationToken);
await using var transaction = await connection.BeginTransactionAsync(cancellationToken);

try
{
    var orderId = await connection.ExecuteScalarAsync<long>(
        insertOrderSql,
        order,
        transaction);

    await connection.ExecuteAsync(
        insertItemsSql,
        order.Items.Select(item => new { orderId, item.ProductId, item.Quantity }),
        transaction);

    await transaction.CommitAsync(cancellationToken);
}
catch
{
    await transaction.RollbackAsync(cancellationToken);
    throw;
}
```

Если забыть передать `transaction` в одну из команд, она может выполниться вне общей транзакции.

Транзакция одной БД не обеспечивает атомарность между БД и брокером сообщений. Для такого сценария по-прежнему нужен Outbox или другой механизм согласования.

## Buffered и unbuffered

По умолчанию Dapper полностью читает результат и возвращает буферизированную коллекцию.

**Buffered:**

- быстрее освобождает reader и соединение;
- удобен для обычных небольших результатов;
- требует памяти под весь результат.

**Unbuffered:**

- читает строки по мере обработки;
- уменьшает пиковое потребление памяти;
- дольше удерживает соединение и reader;
- требует закончить перечисление до закрытия соединения.

Для синхронного API можно использовать `buffered: false`. В современных версиях Dapper для асинхронного потокового чтения есть `QueryUnbufferedAsync<T>`.

Потоковое чтение не исправляет запрос, который возвращает слишком много данных. Сначала стоит проверить фильтрацию, пагинацию и необходимость выгрузки всего набора.

## Timeout и отмена

Для сложной команды удобно использовать `CommandDefinition`:

```csharp
var command = new CommandDefinition(
    sql,
    new { CustomerId = customerId },
    commandTimeout: 5,
    cancellationToken: cancellationToken);

var orders = await connection.QueryAsync<OrderDto>(command);
```

`commandTimeout` ограничивает выполнение команды на стороне клиента. `CancellationToken` сообщает об отмене драйверу, но фактическая скорость остановки зависит от конкретного провайдера и БД.

## TypeHandler

Если тип БД нельзя напрямую сопоставить с типом C#, можно зарегистрировать `SqlMapper.TypeHandler<T>`.

Типичные примеры:

- strongly typed ID;
- нестандартный JSON-тип;
- value object;
- тип провайдера БД.

TypeHandler полезен для небольшого устойчивого преобразования. Сложную бизнес-логику лучше не прятать в глобальный mapping.

## Чего Dapper не делает

- Не строит SQL из LINQ.
- Не отслеживает изменения объектов.
- Не вызывает автоматически `UPDATE` после изменения свойства.
- Не управляет отношениями и cascade behavior.
- Не создаёт migrations.
- Не поддерживает Identity Map.
- Не определяет границы транзакции.
- Не предотвращает N+1.
- Не выбирает индексы и execution plan.

Если приложение хочет эти возможности, их придётся реализовать самостоятельно или использовать полноценную ORM.

## Типичные проблемы

| Проблема | Причина | Что делать |
|---|---|---|
| SQL injection | Значение вставили в строку SQL | Использовать параметры и allowlist для идентификаторов |
| N+1 | Запрос связей выполняется в цикле | JOIN, batch-запрос или `QueryMultiple` |
| Дубли one-to-many | JOIN вернул родителя для каждого ребёнка | Объединять через словарь |
| Неверный mapping | Имена столбцов не совпали со свойствами | Явные aliases и тест mapping |
| Ошибка `splitOn` | Неправильно выбрана граница объектов | Явно назвать столбец начала следующего объекта |
| Частичный commit | Не передали transaction одной команде | Передавать один `IDbTransaction` всем операциям |
| Исчерпание pool | Соединения долго открыты или не освобождаются | Короткий scope и `using` / `await using` |
| Большое потребление памяти | Огромный buffered result | Пагинация, ограничение выборки или streaming |
| Медленный запрос | Плохой SQL, индекс или план | Анализировать запрос в самой БД |
| SQL размазан по коду | Запросы создаются в контроллерах и сервисах | Выделить query/command-классы или persistence-слой |

## Dapper и EF Core

| Dapper | EF Core |
|---|---|
| SQL пишет разработчик | SQL обычно строится из LINQ |
| Нет Change Tracker | Есть Change Tracker |
| Нет LINQ translation | Есть провайдер запросов |
| Связи собираются вручную | Есть navigation properties и loading strategies |
| Нет migrations в ядре | Есть migrations |
| Прозрачная форма SQL | Быстрее писать обычный CRUD |
| Меньше инфраструктуры | Больше готовых механизмов |

Dapper не гарантирует, что запрос будет быстрее EF Core. Основное время часто тратится внутри БД. Его преимущества — меньшая клиентская обвязка и полный контроль над SQL.

## Когда выбирать Dapper

Dapper подходит, если:

- команда уверенно пишет и оптимизирует SQL;
- read-модель заметно отличается от доменных сущностей;
- нужны сложные JOIN, оконные функции или provider-specific SQL;
- важно явно контролировать число запросов и набор столбцов;
- tracking и автоматическое сохранение графа не нужны;
- схема управляется отдельным инструментом migrations.

EF Core удобнее, если большая часть работы — обычный CRUD, изменение связанных сущностей и эволюция схемы внутри .NET-проекта.

Часто разумен гибридный подход:

```text
EF Core → команды и изменение агрегатов
Dapper  → сложные чтения, отчёты и read-модели
```

Использовать обе библиотеки стоит только там, где разделение действительно уменьшает сложность. Если Dapper применяется для одного измеренно медленного запроса, необязательно переписывать весь persistence-слой.

## Что спрашивают на собеседовании

**Почему Dapper называют micro-ORM?** Он параметризует SQL и материализует результат, но не предоставляет полный жизненный цикл сущности.

**Есть ли у Dapper Change Tracker?** Нет. `UPDATE` нужно вызывать явно.

**Кто управляет connection pool?** ADO.NET-провайдер БД, а не Dapper.

**Как избежать SQL injection?** Передавать значения параметрами, а динамические имена выбирать из allowlist.

**Что делает `splitOn`?** Указывает, с какого столбца начинается mapping следующего объекта.

**Почему возникает N+1?** Dapper не знает о связях и выполнит столько запросов, сколько вызовет приложение.

**Как выполнить несколько изменений атомарно?** Открыть транзакцию и передать её каждой команде.

**Чем опасен unbuffered-режим?** Reader и соединение остаются занятыми до окончания перечисления.

## Источники

- [Официальный README Dapper](https://github.com/DapperLib/Dapper/blob/main/Readme.md)
- [Исходный код Dapper](https://github.com/DapperLib/Dapper)
