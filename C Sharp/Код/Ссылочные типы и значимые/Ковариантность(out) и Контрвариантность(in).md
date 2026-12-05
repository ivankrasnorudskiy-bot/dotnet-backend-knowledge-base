# Ковариантность (`out`) и контрвариантность (`in`)

`Cat` наследуется от `Animal`, поэтому кошку можно присвоить переменной типа `Animal`. **Вариантность** определяет, когда аналогичное присваивание возможно для обобщённых интерфейсов и делегатов, например для `IEnumerable<Cat>` и `IEnumerable<Animal>`.

| Вариант | Как используется `T` | Какое присваивание возможно |
| --- | --- | --- |
| **Ковариантность** `out T` | Интерфейс выдаёт значения `T`. | `IEnumerable<Cat>` → `IEnumerable<Animal>` |
| **Контрвариантность** `in T` | Интерфейс принимает значения `T`. | `IComparer<Animal>` → `IComparer<Cat>` |
| **Инвариантность** `T` | Параметр типа без `in` и `out`. Например, список и выдаёт, и принимает элементы. | `List<Cat>` и `List<Animal>` — разные типы. |

## Ковариантность (`out`)

Если код хочет **получать животных**, последовательность кошек ему подходит. Каждый полученный элемент можно использовать как `Animal`. У `IEnumerable<out T>` есть перечисление элементов, а операция добавления в этот интерфейс не входит.

> [!example] Передать последовательность кошек туда, где читают животных
> ```csharp
> IEnumerable<Cat> cats = new[] { new Cat() };
> IEnumerable<Animal> animals = cats;
>
> foreach (Animal animal in animals)
>     Console.WriteLine(animal.GetType().Name); // Cat
>
> class Animal { }
> class Cat : Animal { }
> ```

## Контрвариантность (`in`)

Если сравнение умеет **принимать любых животных**, ему можно передать и двух кошек. Поэтому `IComparer<Animal>` подходит на место `IComparer<Cat>`.

> [!example] Сравнить кошек общим правилом для животных
> ```csharp
> IComparer<Animal> byAge = Comparer<Animal>.Create(
>     (left, right) => left.Age.CompareTo(right.Age));
> IComparer<Cat> catComparer = byAge;
>
> int result = catComparer.Compare(new Cat { Age = 2 }, new Cat { Age = 5 });
> Console.WriteLine(result); // -1
>
> class Animal
> {
>     public int Age { get; init; }
> }
>
> class Cat : Animal { }
> ```

## Инвариантность

`List<T>` позволяет читать и добавлять элементы. Из `List<Cat>` можно получить кошек через `IEnumerable<Animal>`. Присвоить сам список переменной `List<Animal>` нельзя: через такую переменную можно было бы положить в список кошек собаку.

> [!example] Список кошек
> ```csharp
> var cats = new List<Cat> { new Cat() };
> IEnumerable<Animal> animals = cats; // Чтение через интерфейс доступно.
> // List<Animal> animalList = cats;  // Такое присваивание не компилируется.
>
> class Animal { }
> class Cat : Animal { }
> ```

## Где объявляются `out` и `in`

Модификатор ставится перед параметром типа в объявлении **обобщённого интерфейса или делегата**. Вариантное присваивание работает для ссылочных аргументов типа. Например, `IEnumerable<int>` не преобразуется в `IEnumerable<object>`, хотя отдельно взятое значение `int` можно упаковать в `object`.

```csharp
interface ISource<out T>
{
    T Get();
}

interface ITarget<in T>
{
    void Put(T value);
}
```

## Вариантность делегатов

У `Func<TResult>` результат объявлен с `out`, а у `Action<T>` аргумент — с `in`. Направление присваивания такое же, как у обобщённых интерфейсов.

> [!example] Получить кошку и обработать её как животное
> ```csharp
> Func<Cat> createCat = () => new Cat();
> Func<Animal> createAnimal = createCat;
>
> Action<Animal> printAnimal = animal => Console.WriteLine(animal.GetType().Name);
> Action<Cat> printCat = printAnimal;
>
> printAnimal(createAnimal()); // Cat
> printCat(new Cat());         // Cat
>
> class Animal { }
> class Cat : Animal { }
> ```

[Вариантность в обобщениях .NET](https://learn.microsoft.com/en-us/dotnet/standard/generics/covariance-and-contravariance)
