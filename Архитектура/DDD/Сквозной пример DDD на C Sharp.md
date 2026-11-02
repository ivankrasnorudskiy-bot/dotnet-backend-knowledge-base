# Сквозной пример DDD на C Sharp

Рассмотрим сценарий подтверждения заказа в контексте продаж.

Бизнес-правила:

- подтвердить можно только черновик;
- в заказе должна быть хотя бы одна позиция;
- после подтверждения состав заказа менять нельзя;
- успешное подтверждение создаёт доменное событие.

Цель примера — показать распределение ответственности, а не построить полный интернет-магазин.

## Структура solution

```text
Ordering.sln
├── Ordering.Domain
│   ├── Orders
│   │   ├── Order.cs
│   │   ├── OrderItem.cs
│   │   ├── OrderId.cs
│   │   ├── OrderConfirmedDomainEvent.cs
│   │   └── IOrderRepository.cs
│   └── Shared
│       ├── Money.cs
│       ├── Entity.cs
│       └── DomainException.cs
├── Ordering.Application
│   └── ConfirmOrder
│       ├── ConfirmOrderCommand.cs
│       └── ConfirmOrderHandler.cs
├── Ordering.Infrastructure
│   ├── Persistence
│   │   ├── OrderingDbContext.cs
│   │   ├── OrderConfiguration.cs
│   │   └── EfOrderRepository.cs
│   └── Time
│       └── SystemClock.cs
└── Ordering.Api
    └── Endpoints
        └── ConfirmOrderEndpoint.cs
```

Направление зависимостей:

```text
Application ──▶ Domain
Infrastructure ──▶ Domain + Application abstractions
Api ──▶ Application
Api запускает регистрацию Infrastructure в composition root
```

`Domain` не ссылается на ASP.NET Core, Entity Framework Core или брокер сообщений.

## Domain: идентификаторы и событие

```csharp
public readonly record struct OrderId(Guid Value)
{
    public static OrderId New() => new(Guid.NewGuid());
}

public readonly record struct CustomerId(Guid Value);
public readonly record struct ProductId(Guid Value);

public sealed record OrderConfirmedDomainEvent(
    OrderId OrderId,
    CustomerId CustomerId,
    DateTimeOffset ConfirmedAt) : IDomainEvent;
```

Разные типы идентификаторов не позволяют случайно передать `CustomerId` вместо `OrderId`. Событие описывает уже произошедший факт и не содержит инфраструктурного кода.

## Domain: агрегат Order

```csharp
public sealed class Order : Entity
{
    private readonly List<OrderItem> _items = [];

    public OrderId Id { get; private set; }
    public CustomerId CustomerId { get; private set; }
    public OrderStatus Status { get; private set; }
    public IReadOnlyCollection<OrderItem> Items => _items.AsReadOnly();

    private Order() { }

    private Order(OrderId id, CustomerId customerId)
    {
        Id = id;
        CustomerId = customerId;
        Status = OrderStatus.Draft;
    }

    public static Order CreateDraft(CustomerId customerId)
        => new(OrderId.New(), customerId);

    public void AddItem(ProductId productId, Money price, int quantity)
    {
        EnsureDraft();

        if (quantity <= 0)
            throw new DomainException("Количество должно быть больше нуля");

        _items.Add(new OrderItem(productId, price, quantity));
    }

    public void Confirm(DateTimeOffset confirmedAt)
    {
        EnsureDraft();

        if (_items.Count == 0)
            throw new DomainException("Нельзя подтвердить пустой заказ");

        Status = OrderStatus.Confirmed;

        Raise(new OrderConfirmedDomainEvent(
            Id,
            CustomerId,
            confirmedAt));
    }

    private void EnsureDraft()
    {
        if (Status != OrderStatus.Draft)
            throw new DomainException("Изменять можно только черновик");
    }
}
```

Инварианты защищены внутри `Order`. Нельзя подтвердить заказ прямым присваиванием статуса или изменить публичный список позиций.

Application layer не вычисляет допустимые переходы состояния. Он только вызывает публичную доменную операцию.

## Domain: интерфейс репозитория

```csharp
public interface IOrderRepository
{
    Task<Order?> GetAsync(
        OrderId id,
        CancellationToken cancellationToken);

    Task AddAsync(
        Order order,
        CancellationToken cancellationToken);
}
```

Интерфейс говорит на языке домена и работает с корнем агрегата. В нём нет `DbSet`, SQL или `IQueryable`.

## Application: команда

```csharp
public sealed record ConfirmOrderCommand(Guid OrderId);
```

Команда — входная модель use case. Она не является доменной сущностью и не обязана копировать структуру `Order`.

## Application: обработчик сценария

```csharp
public sealed class ConfirmOrderHandler
{
    private readonly IOrderRepository _orders;
    private readonly IUnitOfWork _unitOfWork;
    private readonly IClock _clock;

    public ConfirmOrderHandler(
        IOrderRepository orders,
        IUnitOfWork unitOfWork,
        IClock clock)
    {
        _orders = orders;
        _unitOfWork = unitOfWork;
        _clock = clock;
    }

    public async Task Handle(
        ConfirmOrderCommand command,
        CancellationToken cancellationToken)
    {
        var orderId = new OrderId(command.OrderId);

        var order = await _orders.GetAsync(orderId, cancellationToken)
            ?? throw new NotFoundException("Заказ не найден");

        order.Confirm(_clock.UtcNow);

        await _unitOfWork.SaveChangesAsync(cancellationToken);
    }
}
```

Handler отвечает за последовательность:

1. преобразовать входные данные;
2. загрузить агрегат;
3. вызвать доменную операцию;
4. сохранить транзакцию.

В нём нет проверки `_items.Count == 0`: это бизнес-инвариант `Order`, а не правило конкретного API.

## Infrastructure: отображение Entity Framework Core

```csharp
public sealed class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        builder.ToTable("orders");

        builder.HasKey(x => x.Id);

        builder.Property(x => x.Id)
            .HasConversion(id => id.Value, value => new OrderId(value));

        builder.Property(x => x.CustomerId)
            .HasConversion(id => id.Value, value => new CustomerId(value));

        builder.Property(x => x.Status)
            .HasConversion<string>();

        builder.HasMany(x => x.Items)
            .WithOne()
            .HasForeignKey("OrderId");

        builder.Navigation(x => x.Items)
            .UsePropertyAccessMode(PropertyAccessMode.Field);
    }
}
```

Entity Framework Core работает с приватной коллекцией через backing field. Домен не открывает сеттеры только ради ORM — объектно-реляционного отображения.

## Infrastructure: реализация репозитория

```csharp
public sealed class EfOrderRepository : IOrderRepository
{
    private readonly OrderingDbContext _dbContext;

    public EfOrderRepository(OrderingDbContext dbContext)
    {
        _dbContext = dbContext;
    }

    public Task<Order?> GetAsync(
        OrderId id,
        CancellationToken cancellationToken)
    {
        return _dbContext.Orders
            .Include(x => x.Items)
            .SingleOrDefaultAsync(x => x.Id == id, cancellationToken);
    }

    public Task AddAsync(
        Order order,
        CancellationToken cancellationToken)
    {
        _dbContext.Orders.Add(order);
        return Task.CompletedTask;
    }
}
```

Реализация знает о способе загрузки полного агрегата. Application layer зависит только от `IOrderRepository`.

`OrderingDbContext` может одновременно реализовать `IUnitOfWork`, потому что change tracker уже собирает изменения и `SaveChangesAsync` фиксирует их транзакционно.

## API: тонкая транспортная граница

```csharp
app.MapPost(
    "/orders/{orderId:guid}/confirm",
    async (
        Guid orderId,
        ConfirmOrderHandler handler,
        CancellationToken cancellationToken) =>
    {
        await handler.Handle(
            new ConfirmOrderCommand(orderId),
            cancellationToken);

        return Results.NoContent();
    });
```

Endpoint разбирает HTTP-запрос и запускает use case. Он не загружает `DbContext`, не меняет `Status` и не рассчитывает доменные правила.

Ошибки `DomainException`, `NotFoundException` и конфликты конкурентного обновления обычно преобразуются в HTTP-ответы централизованным exception handler.

## Что происходит с доменным событием

После `Order.Confirm` внутри агрегата находится `OrderConfirmedDomainEvent`.

Один из вариантов обработки:

1. Перед `SaveChanges` собрать события из отслеживаемых агрегатов.
2. Вызвать внутренние handlers, изменения которых должны войти в ту же транзакцию.
3. Преобразовать необходимые факты в integration messages.
4. Записать integration messages в таблицу outbox той же транзакцией.
5. После commit отдельный worker отправит сообщения в брокер.
6. После успешной отправки пометит outbox-запись обработанной.

Так база и будущая публикация фиксируются атомарно. Прямой вызов брокера из `Order.Confirm` связал бы Domain с инфраструктурой и создал проблему двойной записи.

## Тест доменной модели

Для проверки инвариантов не нужны web-сервер и база:

```csharp
[Fact]
public void Пустой_заказ_нельзя_подтвердить()
{
    var order = Order.CreateDraft(new CustomerId(Guid.NewGuid()));

    var action = () => order.Confirm(DateTimeOffset.UtcNow);

    action.Should()
        .Throw<DomainException>()
        .WithMessage("Нельзя подтвердить пустой заказ");
}

[Fact]
public void Подтверждение_создаёт_доменное_событие()
{
    var order = Order.CreateDraft(new CustomerId(Guid.NewGuid()));
    order.AddItem(
        new ProductId(Guid.NewGuid()),
        new Money(100, "RUB"),
        1);

    order.Confirm(DateTimeOffset.UtcNow);

    order.DomainEvents.Should()
        .ContainSingle(x => x is OrderConfirmedDomainEvent);
}
```

Интеграционными тестами отдельно проверяют mapping Entity Framework Core, транзакции, репозиторий и outbox.

## Полный поток запроса

```text
HTTP POST
  ↓
Endpoint создаёт ConfirmOrderCommand
  ↓
Handler загружает Order через repository
  ↓
Order.Confirm проверяет инварианты
  ↓
Order регистрирует OrderConfirmedDomainEvent
  ↓
Unit of Work сохраняет агрегат и outbox
  ↓
Worker публикует integration message
```

Каждый слой решает свою задачу:

- API — транспорт;
- Application — сценарий;
- Domain — бизнес-решение;
- Infrastructure — техническое выполнение.

## Что здесь можно упростить

Для маленького CRUD-сервиса четыре проекта, репозиторий и диспетчер событий могут быть избыточны. Можно оставить те же логические границы в одном проекте или использовать `DbContext` напрямую в application handler.

Необходимо сохранять не количество абстракций, а ключевое разделение: транспорт и база не должны становиться местом, где случайно живут бизнес-правила.

## Коротко для собеседования

> В C# доменную модель обычно помещают в независимую class library. Aggregate Root защищает инварианты методами и закрытым состоянием. Application handler загружает агрегат через repository, вызывает доменную операцию и фиксирует Unit of Work. Infrastructure реализует repository через EF Core, а API остаётся тонким. Доменное событие регистрируется агрегатом; внешнее сообщение надёжно публикуется через Outbox после преобразования в отдельный интеграционный контракт.

## Источники

- [Microsoft Learn: DDD-ориентированный сервис на .NET](https://learn.microsoft.com/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/ddd-oriented-microservice)
- [Microsoft Learn: реализация доменной модели на .NET](https://learn.microsoft.com/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/net-core-microservice-domain-model)
- [Microsoft Learn: слой хранения](https://learn.microsoft.com/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/infrastructure-persistence-layer-design)
