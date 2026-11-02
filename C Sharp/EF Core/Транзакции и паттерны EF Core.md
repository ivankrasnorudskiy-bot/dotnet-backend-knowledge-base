#officer

## Транзакция одного `SaveChanges`

Для реляционного провайдера один вызов `SaveChanges` по умолчанию выполняет необходимые команды атомарно, если провайдер поддерживает транзакции:

```csharp
db.Orders.Add(order);
db.OutboxMessages.Add(outboxMessage);

await db.SaveChangesAsync(cancellationToken);
```

Либо сохранятся обе записи, либо ни одна. Для Outbox это ключевое свойство: бизнес-изменение и сообщение должны попасть в одну локальную транзакцию.

Не нужно оборачивать каждый `SaveChanges` в ручной `BeginTransaction`. В большинстве use cases встроенной транзакции достаточно.

## Несколько `SaveChanges`

Без внешней транзакции:

```csharp
await db.SaveChangesAsync(); // транзакция 1

// Если здесь произойдёт сбой, первая часть уже зафиксирована.

await db.SaveChangesAsync(); // транзакция 2
```

Если два сохранения образуют одну бизнес-операцию:

```csharp
await using var transaction = await db.Database.BeginTransactionAsync(cancellationToken);

try
{
    await db.SaveChangesAsync(cancellationToken);

    await RecalculateSomething(db, cancellationToken);
    await db.SaveChangesAsync(cancellationToken);

    await transaction.CommitAsync(cancellationToken);
}
catch
{
    await transaction.RollbackAsync(cancellationToken);
    throw;
}
```

Сначала стоит спросить, нельзя ли изменить модель так, чтобы был один `SaveChanges`.

## Savepoints

Если `SaveChanges` вызывается внутри уже открытой транзакции, EF может создать savepoint. При ошибке сохранения он откатывается к этой точке, а не обязательно уничтожает всю транзакцию.

Savepoints зависят от провайдера и настроек. Например, особые режимы соединения могут их отключать. Нельзя строить retry-логику на предположении без проверки конкретного provider.

## Execution Strategy и транзакции

Retrying execution strategy повторяет операции при transient failures. Ручная транзакция должна выполняться как единый повторяемый блок через strategy:

```csharp
var strategy = db.Database.CreateExecutionStrategy();

await strategy.ExecuteAsync(async () =>
{
    await using var transaction = await db.Database.BeginTransactionAsync();

    // Повторяемый блок работы.
    await db.SaveChangesAsync();

    await transaction.CommitAsync();
});
```

Любой retry требует идемпотентности. Если внутри блока вызывается внешний HTTP API, повтор транзакционного delegate может повторить внешний эффект.

## `DbContext` как Unit of Work

`DbContext` уже выполняет основные обязанности Unit of Work:

- identity map и tracking;
- накопление изменений;
- порядок команд;
- общая транзакция `SaveChanges`;
- concurrency checks.

Поэтому собственный `IUnitOfWork` полезен, когда даёт архитектурную границу:

```csharp
public interface IUnitOfWork
{
    Task<int> SaveChangesAsync(CancellationToken cancellationToken);
}
```

Если интерфейс просто переименовывает один метод без необходимости изолировать application layer, ценность невелика.

## Repository поверх EF Core

`DbSet<T>` уже похож на Repository, а `DbContext` — на Unit of Work. Дополнительный Repository оправдан, когда:

- скрывает сложный запрос загрузки aggregate root;
- не даёт слоям выше собирать произвольный SQL;
- выражает доменные операции: `GetForPayment`, `FindActiveSubscription`;
- изолирует доменный/application слой от EF Core;
- централизует важную политику загрузки и блокировок.

Слабый generic repository:

```csharp
Add(T entity)
Update(T entity)
Delete(T entity)
IQueryable<T> GetAll()
```

Он часто дублирует `DbSet`, протекает через `IQueryable` и всё равно не скрывает особенности EF.

Важно: repository не должен делать `SaveChanges` в каждом методе. Иначе одна бизнес-операция распадается на несколько транзакций.

## Optimistic concurrency

EF Core предполагает, что конфликт редок. При чтении запоминается concurrency token, а `UPDATE` включает его в `WHERE`:

```sql
UPDATE orders
SET status = @status
WHERE id = @id AND version = @originalVersion;
```

Если строка уже изменена, затронуто `0 rows`, и EF выбрасывает `DbUpdateConcurrencyException`.

Для SQL Server часто используют `rowversion`:

```csharp
public byte[] Version { get; private set; } = null!;
```

```csharp
builder.Property(x => x.Version)
    .IsRowVersion();
```

Для других БД можно использовать нативный token провайдера или application-managed `Guid`/number с `IsConcurrencyToken()`.

## Стратегии разрешения конфликта

После `DbUpdateConcurrencyException` нельзя бездумно повторить тот же `SaveChanges`. Нужно выбрать бизнес-правило:

- **Store wins** — отбросить локальные изменения и перечитать БД.
- **Client wins** — обновить original token и попытаться перезаписать БД.
- **Merge** — объединить изменения по правилам предметной области.
- Вернуть `409 Conflict`, чтобы клиент принял решение.
- Повторить всю команду на свежем состоянии, если она детерминирована и безопасна.

```csharp
try
{
    await db.SaveChangesAsync(cancellationToken);
}
catch (DbUpdateConcurrencyException exception)
{
    foreach (var entry in exception.Entries)
    {
        var databaseValues = await entry.GetDatabaseValuesAsync(cancellationToken);

        if (databaseValues is null)
            throw new EntityWasDeletedException();

        entry.OriginalValues.SetValues(databaseValues);
        // Здесь нужна доменная merge/retry policy.
    }

    throw;
}
```

## Lost update

Без concurrency token два пользователя могут прочитать версию `A`, независимо изменить её и сохранить. Последний `UPDATE` молча затрёт часть предыдущего результата.

Уровень isolation не всегда решает этот сценарий, особенно если чтение и пользовательское редактирование разделены временем. Version token явно сообщает о конфликте между чтением и записью.

## Isolation level и короткие транзакции

Высокий isolation level может защищать согласованность, но увеличивает блокировки или вероятность serialization failures. Транзакцию нельзя держать открытой, пока пользователь думает, сервис ждёт HTTP или выполняется долгая бизнес-операция.

Практическое правило:

```text
транзакция охватывает минимальный набор операций БД
и не включает внешнее ожидание
```

## Распределённая операция

Локальная транзакция БД не может атомарно включить публикацию в брокер или HTTP-вызов:

```text
COMMIT БД
→ сбой
→ сообщение не опубликовано
```

Типовое решение — Transactional Outbox:

1. Изменить бизнес-данные.
2. Добавить запись outbox в тот же `DbContext`.
3. Выполнить один `SaveChanges`.
4. Отдельный publisher доставляет сообщение с retry.

На стороне consumer нужны Inbox/idempotency, потому что доставка обычно at least once.

## `ExecuteUpdate` рядом с tracked entities

```csharp
var employee = await db.Employees.SingleAsync(x => x.Id == id);

await db.Employees
    .Where(x => x.Id == id)
    .ExecuteUpdateAsync(setters => setters.SetProperty(x => x.Salary, 100_000));

// employee.Salary всё ещё содержит старое значение.
```

Set-based команды обходят Change Tracker. Не следует смешивать их с изменением тех же tracked entities без явной перезагрузки или нового context.

## Что спрашивают на собеседовании

**Транзакционен ли `SaveChanges`?** Один вызов для relational provider обычно выполняет все свои команды в транзакции.

**Нужен ли Unit of Work поверх EF Core?** `DbContext` уже реализует механику UoW; интерфейс добавляют ради архитектурной границы, а не по ритуалу.

**Как избежать lost update?** Concurrency token + обработка `DbUpdateConcurrencyException` по бизнес-правилу.

**Как атомарно сохранить данные и отправить событие?** Не общей транзакцией с брокером, а локальной транзакцией данных + Outbox.

## Короткий ответ

> Один `SaveChanges` обычно атомарен. Я стараюсь укладывать use case в один вызов; несколько сохранений объединяю явной транзакцией только при необходимости. `DbContext` уже Unit of Work, поэтому дополнительный repository должен выражать доменные запросы, а не копировать `DbSet`. Конкурентные записи защищаю version token и обрабатываю `DbUpdateConcurrencyException`. Для БД плюс брокер использую Outbox, а не надеюсь на распределённую транзакцию.

## Источники

- [Transactions](https://learn.microsoft.com/ef/core/saving/transactions)
- [Handling concurrency conflicts](https://learn.microsoft.com/ef/core/saving/concurrency)
- [Connection resiliency](https://learn.microsoft.com/ef/core/miscellaneous/connection-resiliency)
