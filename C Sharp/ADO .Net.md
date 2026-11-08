#officer

# ADO.NET

**ADO.NET** — базовый API .NET для прямой работы с источниками данных. Он предоставляет соединение, команду, параметры, поток чтения результатов и транзакцию.

ADO.NET не является ORM. Он не строит SQL, не отслеживает изменения объектов и не преобразует граф сущностей в таблицы. Разработчик сам управляет SQL, параметрами и mapping строк в объекты.

> [!summary] Короткий ответ на собеседовании
> ADO.NET — низкоуровневый слой доступа к БД в .NET. Приложение открывает соединение, создаёт параметризованную команду, выполняет её и читает строки через `DataReader`. Конкретный provider реализует протокол БД, connection pool и особенности типов. Dapper и EF Core в итоге используют этот слой или API провайдера под капотом.

## Где находится ADO.NET

```text
Приложение
    ↓
EF Core / Dapper / ручной SQL
    ↓
ADO.NET provider
    ↓
Протокол конкретной БД
    ↓
SQL Server / PostgreSQL / другая БД
```

ADO.NET задаёт общие абстракции из `System.Data.Common`, а provider реализует их для конкретной БД.

Примеры:

| База | Provider | Соединение |
|---|---|---|
| SQL Server | `Microsoft.Data.SqlClient` | `SqlConnection` |
| PostgreSQL | `Npgsql` | `NpgsqlConnection` |
| SQLite | `Microsoft.Data.Sqlite` | `SqliteConnection` |

Абстракции похожи, но синтаксис параметров, поддержка типов, bulk-операций, отмены и реального async зависят от provider.

## Основные объекты

| Объект | Ответственность |
|---|---|
| `DbDataSource` | Хранит конфигурацию provider и создаёт соединения |
| `DbConnection` | Представляет логическое соединение с БД |
| `DbCommand` | SQL, параметры, timeout и способ выполнения |
| `DbParameter` | Значение и тип параметра команды |
| `DbDataReader` | Последовательно читает строки результата |
| `DbTransaction` | Объединяет команды в локальную транзакцию |

У provider есть конкретные реализации: `SqlCommand`, `NpgsqlCommand`, `SqlDataReader` и другие.

## Базовый жизненный цикл запроса

```text
Получить соединение
→ открыть соединение
→ создать command
→ добавить параметры
→ выполнить command
→ прочитать результат
→ закрыть reader
→ вернуть соединение в pool
```

Пример чтения одной записи через общие абстракции:

```csharp
public sealed class OrderRepository(DbDataSource dataSource)
{
    public async Task<OrderDto?> GetAsync(
        long orderId,
        CancellationToken cancellationToken)
    {
        await using var connection =
            await dataSource.OpenConnectionAsync(cancellationToken);

        await using var command = connection.CreateCommand();
        command.CommandText = """
            SELECT id, number, total
            FROM orders
            WHERE id = @id
            """;
        command.CommandTimeout = 5;

        var idParameter = command.CreateParameter();
        idParameter.ParameterName = "@id";
        idParameter.DbType = DbType.Int64;
        idParameter.Value = orderId;
        command.Parameters.Add(idParameter);

        await using var reader = await command.ExecuteReaderAsync(
            CommandBehavior.SingleRow,
            cancellationToken);

        if (!await reader.ReadAsync(cancellationToken))
        {
            return null;
        }

        var idOrdinal = reader.GetOrdinal("id");
        var numberOrdinal = reader.GetOrdinal("number");
        var totalOrdinal = reader.GetOrdinal("total");

        return new OrderDto(
            reader.GetInt64(idOrdinal),
            reader.GetString(numberOrdinal),
            reader.GetDecimal(totalOrdinal));
    }
}
```

Здесь явно видна работа, которую Dapper обычно скрывает: создание параметров, вызов `DataReader` и mapping столбцов в объект.

## Способы выполнения команды

### ExecuteReader

Возвращает строки результата:

```csharp
await using var reader =
    await command.ExecuteReaderAsync(cancellationToken);

while (await reader.ReadAsync(cancellationToken))
{
    // Прочитать текущую строку.
}
```

Используется для `SELECT` и команд, возвращающих result set.

### ExecuteScalar

Возвращает первое значение первой строки:

```csharp
command.CommandText =
    "SELECT COUNT(*) FROM orders WHERE customer_id = @customerId";

var result = await command.ExecuteScalarAsync(cancellationToken);
var count = Convert.ToInt64(result);
```

Подходит для `COUNT`, `SUM`, generated ID и других одиночных значений.

### ExecuteNonQuery

Выполняет команду без result set и обычно возвращает число затронутых строк:

```csharp
command.CommandText = """
    UPDATE orders
    SET status = @status
    WHERE id = @id
    """;

var affectedRows = await command.ExecuteNonQueryAsync(cancellationToken);

if (affectedRows != 1)
{
    throw new InvalidOperationException("Заказ не найден");
}
```

Используется для `INSERT`, `UPDATE`, `DELETE` и DDL.

## Параметры

Значения нельзя вставлять в SQL конкатенацией или интерполяцией:

```csharp
// Плохо: SQL injection и проблемы с форматированием значения.
command.CommandText =
    $"SELECT * FROM users WHERE email = '{email}'";
```

Правильный вариант:

```csharp
command.CommandText =
    "SELECT id, email FROM users WHERE email = @email";

var parameter = command.CreateParameter();
parameter.ParameterName = "@email";
parameter.DbType = DbType.String;
parameter.Size = 320;
parameter.Value = email;
command.Parameters.Add(parameter);
```

Параметры нужны не только для безопасности. Они также:

- передают значение отдельно от SQL;
- избавляют от ручного экранирования;
- сохраняют тип данных;
- помогают повторно использовать план запроса.

### Тип и размер параметра

Provider может вывести тип автоматически, но неудачный выбор типа или размера способен вызвать неявное преобразование в БД и помешать использованию индекса.

Для критичных запросов полезно явно задавать `DbType`, а для строк — при необходимости `Size`. Конкретные типы, например PostgreSQL `jsonb` или SQL Server table-valued parameter, настраиваются через API provider.

### NULL

SQL `NULL` передаётся как `DBNull.Value`, а не C# `null`:

```csharp
parameter.Value = value is null
    ? DBNull.Value
    : value;
```

При чтении сначала проверяют `IsDBNull`:

```csharp
var description = reader.IsDBNull(descriptionOrdinal)
    ? null
    : reader.GetString(descriptionOrdinal);
```

## DataReader

`DbDataReader` читает результат последовательно, только вперёд. Он не загружает все строки в память заранее и подходит для больших результатов.

```text
ExecuteReader
→ Read первая строка
→ Read следующая строка
→ ...
→ Dispose reader
```

Важные свойства:

- reader удерживает connection до завершения чтения;
- пока reader открыт, это соединение обычно нельзя использовать для другой команды;
- нужно закрывать reader даже при исключении;
- typed getters уменьшают лишние преобразования типов;
- несколько result set читаются через `NextResultAsync`.

Для больших бинарных или текстовых значений можно использовать `CommandBehavior.SequentialAccess`, чтобы читать содержимое последовательно, не загружая его целиком.

### Имя столбца или ordinal

Удобно читать по имени:

```csharp
var id = reader.GetInt64(reader.GetOrdinal("id"));
```

В цикле на множестве строк лучше один раз получить ordinal до цикла, а не искать индекс столбца для каждой строки.

## Connection и connection pool

Создание физического сетевого соединения дорого, поэтому provider обычно использует connection pool.

```text
Open connection
→ получить готовое физическое соединение из pool

Dispose / Close
→ вернуть физическое соединение в pool
```

Закрытие объекта `DbConnection` обычно не разрывает TCP-соединение с БД. Оно освобождает логическое соединение и возвращает физическое соединение в pool.

Практическое правило:

```text
открыть поздно
→ быстро выполнить операцию
→ закрыть рано
```

Поэтому создание connection на одну операцию — нормальная практика. Не нужно хранить одно открытое соединение в singleton.

### От чего зависит отдельный pool

Обычно provider разделяет pools по параметрам connection string и способу аутентификации. Даже отличия в строке подключения могут создать отдельный pool.

Точное поведение зависит от provider, но важно следить за тем, чтобы приложение не создавало множество почти одинаковых connection string.

### Pool exhaustion

Если все соединения заняты, новые операции ждут свободное соединение и затем завершаются timeout.

Типичные причины:

- connection или reader не освобождается;
- транзакция живёт слишком долго;
- запрос медленный;
- слишком много параллельных запросов;
- pool слишком мал относительно допустимой нагрузки;
- БД сама ограничивает число соединений.

Увеличение pool не исправляет медленную БД автоматически. Оно может только увеличить число одновременно конкурирующих запросов.

## Транзакции

Локальная транзакция относится к одному connection:

```csharp
await using var connection =
    await dataSource.OpenConnectionAsync(cancellationToken);
await using var transaction =
    await connection.BeginTransactionAsync(cancellationToken);

try
{
    await using var firstCommand = connection.CreateCommand();
    firstCommand.Transaction = transaction;
    firstCommand.CommandText = insertOrderSql;
    await firstCommand.ExecuteNonQueryAsync(cancellationToken);

    await using var secondCommand = connection.CreateCommand();
    secondCommand.Transaction = transaction;
    secondCommand.CommandText = insertItemsSql;
    await secondCommand.ExecuteNonQueryAsync(cancellationToken);

    await transaction.CommitAsync(cancellationToken);
}
catch
{
    await transaction.RollbackAsync(cancellationToken);
    throw;
}
```

Каждой команде нужно явно назначить `Transaction`. Если забыть это сделать, команда может выполниться вне общей транзакции.

Уровень изоляции можно передать в `BeginTransaction`. Если он не задан, используется значение provider или БД по умолчанию.

Транзакция ADO.NET одной БД не делает атомарными запись в БД и отправку сообщения в брокер. Для этого всё равно нужны Outbox, идемпотентность или другой механизм согласования.

## Async и CancellationToken

Основные асинхронные методы:

- `OpenAsync`;
- `ExecuteReaderAsync`;
- `ExecuteScalarAsync`;
- `ExecuteNonQueryAsync`;
- `ReadAsync`;
- `NextResultAsync`;
- `BeginTransactionAsync`;
- `CommitAsync` и `RollbackAsync`.

Они позволяют не удерживать поток во время сетевого ожидания. Но реальная асинхронность и качество отмены зависят от provider: базовая реализация некоторых методов может вызывать синхронный вариант.

`CancellationToken` и `CommandTimeout` решают разные задачи:

- token отменяет работу по инициативе приложения или клиента;
- timeout ограничивает максимальное время выполнения команды.

После timeout или сетевой ошибки connection может оказаться непригодным. Обычно его освобождают, а provider решает, можно ли вернуть физическое соединение в pool.

## Потокобезопасность

Один объект connection, command или reader не следует одновременно использовать из нескольких потоков.

Для параллельных операций обычно создают отдельные логические connections. Provider выдаст им физические соединения из pool.

```text
Операция A → connection A
Операция B → connection B
```

Попытка параллельно выполнять команды через один connection приводит к ошибкам, неявной сериализации или provider-specific поведению.

## DataSet и DataAdapter

Классический ADO.NET также содержит disconnected-модель:

- `DataSet` — набор таблиц и связей в памяти;
- `DataTable` — таблица в памяти;
- `DataAdapter` — загружает данные в `DataSet` и может отправлять изменения обратно.

Эти API встречаются в старых desktop- и .NET Framework-приложениях. В современных backend-сервисах чаще используют `DataReader`, DTO и ORM/micro-ORM, поскольку такой поток проще контролировать и типизировать.

## Типичные проблемы

| Проблема | Причина | Что проверять |
|---|---|---|
| SQL injection | SQL собран строковой интерполяцией | Параметры и allowlist для идентификаторов |
| Pool exhaustion | Connection, reader или transaction живут долго | `using`, длительность запросов, параллелизм |
| Индекс не используется | Параметр получил неподходящий тип | `DbType`, размер и implicit conversion в плане |
| Большое потребление памяти | Результат вручную накопили целиком | Пагинация или последовательная обработка reader |
| N+1 | Команда выполняется внутри цикла | JOIN, batch или изменение формы запроса |
| Частичный commit | Команда не получила transaction | Проверить `command.Transaction` |
| Зависший запрос | Нет timeout и отмены | `CommandTimeout` и `CancellationToken` |
| Ошибка `DBNull` | SQL NULL прочитан как обычное значение | `IsDBNull` и nullable mapping |
| Гонки | Один connection используется параллельно | Отдельный connection на операцию |
| Sync-over-async | Используется `.Result` или `.Wait()` | Async до верхней границы вызова |

## ADO.NET, Dapper и EF Core

| | ADO.NET | Dapper | EF Core |
|---|---|---|---|
| SQL | Пишем сами | Пишем сами | Обычно строится из LINQ |
| Parameters | Вручную | Автоматизированы | Автоматизированы |
| Mapping | Вручную | Автоматический mapping строк | Mapping сущностей и графа |
| Change Tracking | Нет | Нет | Есть |
| Migrations | Нет | Нет в ядре | Есть |
| Контроль SQL | Максимальный | Высокий | Ниже, но можно использовать raw SQL |
| Объём boilerplate | Большой | Небольшой | Небольшой для CRUD |

ADO.NET выбирают напрямую, когда:

- нужен полный контроль над command и reader;
- используется provider-specific функция;
- пишется собственная инфраструктурная библиотека;
- автоматический mapping не нужен;
- важно минимизировать дополнительные абстракции.

Для обычного приложения Dapper часто сохраняет контроль над SQL, но убирает большую часть ручного mapping. EF Core добавляет управление сущностями, LINQ и Change Tracker.

## Что спрашивают на собеседовании

**Что происходит при `Open`?** Provider получает физическое соединение из pool или создаёт новое.

**Что происходит при `Close` или `Dispose`?** Логическое соединение закрывается, а физическое обычно возвращается в pool.

**Кто реализует connection pool?** Provider конкретной БД, а не Dapper или EF Core.

**Чем `ExecuteReader`, `ExecuteScalar` и `ExecuteNonQuery` отличаются?** Первый читает строки, второй возвращает одно значение, третий возвращает число затронутых строк.

**Почему нужно закрывать DataReader?** Он удерживает connection и серверные ресурсы до окончания чтения.

**Как защититься от SQL injection?** Передавать значения через `DbParameter`, а динамические идентификаторы выбирать из allowlist.

**Можно ли использовать один connection параллельно?** Обычно нет; отдельные операции должны использовать отдельные connections из pool.

**Как несколько команд объединить в транзакцию?** Открыть `DbTransaction` и назначить её каждой команде.

**ADO.NET асинхронный сам по себе?** API предоставляет async-методы, но реальная неблокирующая реализация зависит от provider.

## Источники

- [ADO.NET overview — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/ado-net-overview)
- [Data providers — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/data-providers)
- [Retrieving data using DataReader — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/retrieving-data-using-a-datareader)
- [Connection pooling — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/connection-pooling)
- [DbConnection API — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/api/system.data.common.dbconnection)
