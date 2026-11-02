#officer

## С чего начинается модель

У EF Core есть две основные точки истины:

- **Code First / migrations** — C#-модель является источником истины, схема развивается через migrations.
- **Database First / Reverse Engineering** — существующая схема БД является источником истины, `DbContext` и классы генерируются через scaffolding.

`EnsureCreated` — не третья стратегия развития production-схемы. Он полезен для прототипов и тестов, но обходит migrations и плохо сочетается с дальнейшим миграционным развитием.

Подробнее про изменение схемы: [[Миграции EF Core]].

## Как EF строит модель

Приоритет конфигурации:

```text
Conventions < Data Annotations < Fluent API
```

### Конвенции

EF распознаёт типичные соглашения:

- `Id` или `<TypeName>Id` как primary key;
- `CustomerId` + `Customer` как foreign key и navigation;
- nullable-свойство как необязательный столбец;
- коллекция navigation как сторона one-to-many.

Конвенции уменьшают шум, но важные ограничения лучше делать явными.

### Data Annotations

```csharp
public sealed class Customer
{
    public Guid Id { get; private set; }

    [MaxLength(200)]
    public string Name { get; private set; } = null!;
}
```

Аннотации удобны для простых правил, но связывают класс с persistence concerns и покрывают не все возможности.

### Fluent API

```csharp
public sealed class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        builder.ToTable("orders");
        builder.HasKey(x => x.Id);

        builder.Property(x => x.Number)
            .HasMaxLength(32)
            .IsRequired();

        builder.HasIndex(x => x.Number)
            .IsUnique();
    }
}
```

Для нетривиальной модели отдельные `IEntityTypeConfiguration<T>` обычно читаются лучше огромного `OnModelCreating`.

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
}
```

## Ключи и ограничения

Primary key отвечает за identity сущности внутри EF. Уникальный business key лучше выразить отдельным unique index:

```csharp
builder.HasKey(x => x.Id);
builder.HasIndex(x => x.Email).IsUnique();
```

Проверка `AnyAsync` перед вставкой не заменяет unique constraint: два конкурентных запроса могут одновременно пройти проверку. Окончательную защиту обеспечивает БД, а приложение обрабатывает нарушение ограничения.

Полезно явно задавать:

- required/optional;
- максимальную длину строк;
- precision для `decimal`;
- unique и обычные индексы;
- concurrency token;
- правила удаления связей.

Без ограничений модель C# и реальная допустимая модель БД легко расходятся.

## Связи

### One-to-many

```csharp
builder.HasMany(x => x.Items)
    .WithOne(x => x.Order)
    .HasForeignKey(x => x.OrderId)
    .OnDelete(DeleteBehavior.Cascade);
```

Нужно понимать четыре вещи:

1. Где principal, а где dependent.
2. Какое свойство является foreign key.
3. Обязательна ли связь.
4. Что произойдёт при удалении principal.

### One-to-one

Для one-to-one особенно важно явно определить dependent — именно на его таблице находится foreign key.

```csharp
builder.HasOne(x => x.Profile)
    .WithOne(x => x.User)
    .HasForeignKey<UserProfile>(x => x.UserId);
```

### Many-to-many

Неявная join table удобна, пока у связи нет собственных данных. Если у связи появляются `CreatedAt`, роль, порядок или статус, она становится отдельной entity:

```text
Student ← Enrollment → Course
```

## Cascade delete

Cascade delete нельзя выбирать автоматически «потому что удобно».

- Для настоящей части агрегата cascade часто естественен.
- Для независимой сущности удаление родителя не должно случайно удалить историю.
- `Restrict` или `NoAction` заставляет приложение явно решить судьбу зависимых строк.
- Поведение EF и ограничения самой БД должны совпадать.

На собеседовании важно объяснить не API, а бизнес-смысл владения жизненным циклом.

## Value Objects и сложные типы

Value Object можно хранить как owned/complex mapping в зависимости от модели и версии EF Core. Смысл важнее API:

- объект не имеет самостоятельной identity;
- живёт вместе с владельцем;
- обычно изменяется как единое значение;
- конфигурация хранения не должна заставлять доменную модель открывать публичные сеттеры.

```csharp
builder.OwnsOne(x => x.DeliveryAddress, address =>
{
    address.Property(x => x.City).HasColumnName("delivery_city");
    address.Property(x => x.Street).HasColumnName("delivery_street");
});
```

## Закрытые коллекции и backing fields

Доменная модель не обязана отдавать изменяемый `List<T>` ради EF:

```csharp
private readonly List<OrderItem> _items = [];
public IReadOnlyCollection<OrderItem> Items => _items;
```

```csharp
builder.HasMany<OrderItem>("_items")
    .WithOne()
    .HasForeignKey(x => x.OrderId);
```

Так внешний код не обходит методы агрегата, а EF всё равно материализует коллекцию.

## Persistence-модель и доменная модель

Есть два нормальных подхода:

1. **Одна модель** — проще, меньше mapping-кода, подходит большинству CRUD и умеренно сложным доменам.
2. **Раздельные модели** — полезны, когда схема БД и доменная модель сильно различаются или ORM начинает диктовать устройство домена.

Не нужно автоматически создавать отдельный persistence-класс для каждой сущности. Разделение окупается, когда защищает реальную границу, а не только увеличивает число файлов.

## Global Query Filters

Query filter удобен для soft delete и tenant scope:

```csharp
builder.HasQueryFilter(x => !x.IsDeleted && x.TenantId == tenantId);
```

Риски:

- фильтр применяется неявно и может скрыть данные в административном запросе;
- `IgnoreQueryFilters` снимает защиту и требует осознанного использования;
- tenant state особенно опасен вместе с context pooling;
- фильтр не заменяет security boundary на уровне БД и приложения.

## Типичные вопросы

**Fluent API или attributes?** Конвенции — для очевидного, attributes — для простого локального правила, Fluent API — для связей, индексов, owned types и инфраструктурной конфигурации.

**Нужны ли navigation properties с обеих сторон?** Нет. Добавляют только те навигации, которые нужны модели и запросам.

**Почему unique index важнее проверки в коде?** Только ограничение БД атомарно защищает от конкурентной вставки.

**Можно ли держать доменную модель чистой с EF Core?** Да: Fluent API, private constructor, backing fields и field access позволяют не открывать состояние только ради ORM.

## Короткий ответ

> Модель EF Core строится из conventions, annotations и Fluent API, причём Fluent API имеет больший приоритет. Я явно задаю ключи, ограничения, precision, индексы, связи и delete behavior. Foreign key и ownership выражают жизненный цикл данных, а не просто удобство `Include`. Для сложного домена использую backing fields и конфигурации вне Domain; отдельную persistence-модель ввожу только при реальном расхождении моделей.

## Источники

- [Creating and configuring a model](https://learn.microsoft.com/ef/core/modeling/)
- [Relationships](https://learn.microsoft.com/ef/core/modeling/relationships)
- [Backing fields](https://learn.microsoft.com/ef/core/modeling/backing-field)
