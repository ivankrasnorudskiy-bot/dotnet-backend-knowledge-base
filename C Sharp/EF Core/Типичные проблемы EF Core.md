#officer

## Как отвечать про проблему EF Core

На собеседовании полезно идти не от названия метода, а по цепочке:

```text
симптом
  → сколько SQL-команд
  → какой SQL и параметры
  → сколько строк и столбцов
  → какой execution plan
  → что хранит ChangeTracker
  → где проходит транзакция
```

Ниже — проблемы, которые чаще всего проверяют вопросами и небольшими фрагментами кода.

## 1. N+1

**Симптом:** число запросов растёт вместе с числом сущностей; endpoint медленный при большом списке.

**Причина:** lazy/explicit loading или отдельный query внутри цикла.

**Диагностика:** SQL logs показывают один основной запрос и множество почти одинаковых запросов по foreign key.

**Решение:** DTO-проекция, осмысленный `Include` или batch-загрузка по набору ключей.

```csharp
var rows = await db.Orders
    .Select(x => new OrderRow(x.Id, x.Customer.Name, x.Items.Count))
    .ToListAsync();
```

## 2. Cartesian explosion

**Симптом:** один запрос, но БД возвращает неожиданно много строк и повторяет данные root.

**Причина:** несколько `Include` sibling collections в одном SQL.

**Решение:** проекция, `AsSplitQuery` или отдельные ограниченные запросы. `AsSplitQuery` добавляет roundtrip и не гарантирует единый snapshot без транзакции.

Важно отличать от N+1: здесь SQL-команд мало, но result set огромный.

## 3. Over-fetching

**Симптом:** API возвращает десять полей, но SQL читает все столбцы и целый object graph.

**Причина:** загрузка entities с `Include` вместо read-model.

**Решение:** `Select` только необходимых полей, фильтрация и агрегаты в БД.

## 4. Лишний tracking

**Симптом:** read-only endpoint расходует много памяти и CPU, context содержит тысячи entries.

**Причина:** запрос materialize-ит entities в tracking mode.

**Решение:** DTO-проекция, `AsNoTracking`, ограничение размера результата. Если нужен один экземпляр на ключ без сохранения — `AsNoTrackingWithIdentityResolution`.

## 5. Долгоживущий `DbContext`

**Симптом:** старые данные, рост памяти, медленный `DetectChanges`, конфликты экземпляров.

**Причина:** singleton/static context или один context на много сообщений background worker.

**Решение:** один короткий context на Unit of Work; для worker — `IDbContextFactory`; для batch — новый context на порцию данных.

## 6. Параллельные операции на одном context

**Симптом:** `A second operation started on this context...`, нестабильное поведение или повреждённое состояние.

**Причина:** `Task.WhenAll` с одним `DbContext`, fire-and-forget query или пропущенный `await`.

**Решение:** сразу await-ить операцию либо использовать отдельный context для каждой параллельной ветки. Сначала проверить, нужен ли параллелизм БД вообще.

## 7. Два экземпляра entity с одним ключом

**Симптом:** `cannot be tracked because another instance with the same key is already being tracked`.

**Причина:** загрузили tracked entity, затем mapper создал второй объект из DTO и вызвал `Update`.

**Решение:** изменить уже загруженный объект; не смешивать cached/detached graph с tracked graph; сократить lifetime context.

## 8. `Update` detached-графа

**Симптом:** широкий `UPDATE`, затёртые значения, неожиданные операции над дочерними строками.

**Причина:** `db.Update(dto.ToEntity())` помечает неизвестный graph как modified.

**Решение:** загрузить aggregate и вызвать доменные методы. Для узкого update без загрузки — `Attach` и точный `IsModified`, либо `ExecuteUpdate` с условиями и concurrency check.

## 9. Ранний `ToList` или `AsEnumerable`

**Симптом:** приложение загружает много строк, а фильтрует и сортирует в памяти.

**Причина:** materialization произошла до `Where`, `Select`, `Take`.

**Решение:** сохранять `IQueryable` до полной формы SQL и материализовать в конце.

```csharp
var rows = await db.Orders
    .Where(x => x.Status == status)
    .OrderByDescending(x => x.CreatedAt)
    .Take(100)
    .Select(x => new OrderRow(x.Id, x.Number))
    .ToListAsync();
```

## 10. LINQ не переводится или выполняется не там

**Симптом:** exception о translation либо тяжёлая клиентская обработка после явного перехода к LINQ to Objects.

**Причина:** пользовательский C#-метод, неподдерживаемая операция, `AsEnumerable` до ограничения данных.

**Решение:** выразить условие поддерживаемыми операциями, вычислить константу до query, использовать provider function или осознанный raw SQL. Client evaluation допустима только после малого ограниченного результата.

## 11. Нет индекса или условие non-sargable

**Симптом:** LINQ выглядит просто, но БД делает table/index scan.

**Причина:** отсутствует индекс под filter/order, функция применяется к колонке, используется `%text%` или типы приводятся неудачно.

**Решение:** посмотреть actual plan; спроектировать индекс; переписать условие диапазоном; не ждать, что EF создаст нужный индекс во время запроса.

## 12. Медленная глубокая пагинация

**Симптом:** page 1 быстрая, page 10 000 медленная.

**Причина:** `Skip` заставляет БД найти и отбросить предыдущие строки.

**Решение:** keyset/cursor pagination по уникальному порядку и составной индекс. Offset оставить, если нужен произвольный переход и объём приемлем.

## 13. Тысячи entities загружаются для update/delete

**Симптом:** высокая память, долгий tracking и множество команд.

**Причина:** set-based операция реализована через materialization каждой строки.

**Решение:** `ExecuteUpdateAsync` / `ExecuteDeleteAsync`, batch или provider-specific bulk tool. Помнить: set-based API обходит Change Tracker и обычную автоматическую concurrency policy.

## 14. Много `SaveChanges` внутри одного use case

**Симптом:** лишние roundtrip и частично сохранённое состояние после ошибки.

**Причина:** repository сохраняет внутри каждого метода или код фиксирует каждую мелкую операцию отдельно.

**Решение:** накопить изменения и выполнить один `SaveChanges`; если промежуточное сохранение обязательно — явная короткая транзакция.

## 15. Lost update

**Симптом:** последний пользователь молча перезаписал изменения предыдущего.

**Причина:** нет concurrency token или конфликт игнорируется.

**Решение:** `rowversion`/version token; обработать `DbUpdateConcurrencyException` через store wins, client wins, merge, retry команды или `409 Conflict`.

## 16. Retry повторяет внешний эффект

**Симптом:** после transient failure платёж, HTTP-вызов или публикация выполнились повторно.

**Причина:** execution strategy повторила delegate, внутри которого был неидемпотентный внешний I/O.

**Решение:** держать повторяемый блок локальным и идемпотентным; внешнюю публикацию делать через Outbox; использовать idempotency key у внешнего сервиса.

## 17. Lazy loading во время сериализации

**Симптом:** сериализация DTO неожиданно вызывает десятки SQL или уходит в цикл navigation properties.

**Причина:** API сериализует entities с lazy-loading proxies.

**Решение:** не отдавать EF entities наружу; проектировать DTO; отключать lazy loading для серверных API или жёстко контролировать границу.

## 18. Опасная production migration

**Симптом:** deployment держит schema lock, теряет данные или несколько instances одновременно запускают DDL.

**Причина:** auto-migrate на старте, непроверенный generated SQL, `NOT NULL`/rename/backfill одним шагом.

**Решение:** отдельный deployment step, review SQL, тест на production-like данных и expand/contract.

## 19. Context pooling протекает между tenants

**Симптом:** context переиспользует tenant-dependent state другого request.

**Причина:** pooled context фактически переиспользуется, а mutable state настроен как для обычного scoped instance.

**Решение:** не хранить request state в pooled context без специальной factory; явно устанавливать и сбрасывать state; сначала доказать пользу pooling benchmark-ом.

## 20. `ExecuteUpdate` и tracked entity расходятся

**Симптом:** БД обновлена, но уже загруженная entity содержит старое значение и позже может его перезаписать.

**Причина:** set-based update обходит Change Tracker.

**Решение:** не смешивать подходы для одних строк в одном Unit of Work; перезагрузить entity, очистить tracker или использовать новый context.

## Диагностический минимум

Перед исправлением ответить:

1. Сколько SQL-команд выполняет один request?
2. Какой SQL получился и какие параметры переданы?
3. Сколько строк и байт вернула БД?
4. Какой actual execution plan и какие индексы использованы?
5. Запрос tracking или no-tracking?
6. Где произошла материализация?
7. Нет ли запросов внутри цикла или serializer?
8. Сколько entries в `ChangeTracker` перед `SaveChanges`?
9. Где начинается и заканчивается транзакция?
10. Что произойдёт при retry или конкурентной записи?

## Пять коротких вопросов с собеседования

**Почему `Include` может быть медленным?** Он может создать большой JOIN, повторять principal columns и перемножить sibling collections.

**Когда нужен `AsNoTracking`?** Когда загруженные entities не будут изменяться в этом context. Для DTO-проекции tracking обычно и так не нужен.

**Как найти N+1?** Посмотреть количество SQL-команд на один use case; характерны повторяющиеся запросы с разными foreign key.

**Почему нельзя singleton `DbContext`?** Он не потокобезопасен, накапливает tracker и смешивает Unit of Work разных операций.

**Что оптимизировать первым: compiled query или индекс?** Сначала форму SQL, roundtrip, объём данных и execution plan; compiled query оптимизирует только небольшую стоимость подготовки hot query.

## Ответ на собеседовании

> Типичные проблемы EF Core возникают в четырёх местах: форма SQL, число roundtrip, Change Tracker и граница транзакции. Я начинаю с логов SQL и execution plan. N+1 лечу проекцией или явной batch-загрузкой; cartesian explosion — проекцией или split query; read-only запросы — ограниченным DTO и no-tracking. Context держу коротким и не использую параллельно. Массовые изменения делаю set-based, конкурентные записи защищаю version token, а migrations выкатываю отдельно по expand/contract.

## Источники

- [Efficient querying](https://learn.microsoft.com/ef/core/performance/efficient-querying)
- [DbContext lifetime](https://learn.microsoft.com/ef/core/dbcontext-configuration/)
- [Tracking queries](https://learn.microsoft.com/ef/core/querying/tracking)
- [Transactions](https://learn.microsoft.com/ef/core/saving/transactions)
- [Concurrency conflicts](https://learn.microsoft.com/ef/core/saving/concurrency)
- [Managing migrations](https://learn.microsoft.com/ef/core/managing-schemas/migrations/managing)
