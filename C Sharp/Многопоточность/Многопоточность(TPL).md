# TPL и параллелизм

## TPL (Task Parallel Library) в C#

**Task Parallel Library (TPL)** — это компонент .NET Framework, который упрощает разработку многопоточных и параллельных приложений. Она предоставляется через пространство имен **`System.Threading.Tasks`** и позволяет эффективно использовать многопоточность на уровне приложений. TPL абстрагирует работу с потоками, предоставляя удобный и гибкий API для управления задачами.

## Зачем нужна TPL?

До появления TPL разработка многопоточных приложений в .NET требовала работы напрямую с классами уровня потоков, такими как **`Thread`**, **`ThreadPool`**, и **`BackgroundWorker`**. Это было сложно, требовало большого количества низкоуровневого кода и зачастую приводило к багам из-за ручного управления состояниями потоков.

TPL упрощает эту задачу, предоставляя два основных преимущества:

1. Управление задачами асинхронной работы без необходимости вручную управлять потоками.
2. Простая обработка параллельных операций с возможностью масштабирования под оборудование.

---

## Основные компоненты TPL

1. **`Task`** — представляет операцию и её завершение. `Task.Run` ставит работу в очередь пула потоков. Задача асинхронного ввода-вывода может просто ждать уведомления о завершении.
2. **`Task<TResult>`** — расширение `Task`, возвращающее результат вычислений.
3. **Функции для параллельной обработки данных**:
    - `Parallel.For`: выполняет итерации цикла параллельно.
    - `Parallel.ForEach`: параллельно обрабатывает элементы коллекции.
    - `Parallel.Invoke`: запускает несколько действий параллельно.
4. **Планировщик задач** (`TaskScheduler`) — контролирует, как задачи распределяются между потоками.

`ConcurrentExclusiveSchedulerPair` даёт два связанных планировщика. `ConcurrentScheduler` запускает несколько заданий параллельно, как при чтении общего состояния. `ExclusiveScheduler` запускает одно задание без одновременного выполнения других заданий этой пары, как при изменении этого состояния. Это ограничение действует на выполняемое задание. Если асинхронный делегат приостановился на `await`, планировщик может начать другое задание. [Документация .NET](https://learn.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/async-coordination-primitives-advanced)

---

## Примеры использования TPL

### 1. Создание и выполнение задач

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        // Создание и выполнение задачи с помощью Task
        Task task = new Task(() =>
        {
            Console.WriteLine("Задача выполняется...");
        });

        task.Start(); // Запуск задачи
        task.Wait();  // Ожидание завершения задачи
        Console.WriteLine("Задача завершена!");

        // Более компактный способ - Task.Run
        Task.Run(() =>
        {
            Console.WriteLine("Задача запускается через Task.Run");
        }).Wait(); // Ожидаем завершения задачи
    }
}
```

### 2. Использование `Task<TResult>` для получения результата

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        // Создание задачи, которая возвращает значение
        Task<int> task = Task.Run(() =>
        {
            Console.WriteLine("Выполнение задачи...");
            return 42; // Результат операции
        });

        Console.WriteLine($"Результат задачи: {task.Result}"); // Ожидание результата
    }
}
```

### 3. Параллельное выполнение нескольких задач

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        Task task1 = Task.Run(() => Console.WriteLine("Задача 1 выполняется..."));
        Task task2 = Task.Run(() => Console.WriteLine("Задача 2 выполняется..."));
        Task task3 = Task.Run(() => Console.WriteLine("Задача 3 выполняется..."));

        // Ожидаем завершения всех задач
        Task.WaitAll(task1, task2, task3);

        Console.WriteLine("Все задачи завершены.");
    }
}
```

### 4. Параллельные циклы с `Parallel.For` и `Parallel.ForEach`

**`Parallel.For`** для параллельных итераций цикла:

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        Parallel.For(0, 10, i =>
        {
            Console.WriteLine($"Итерация {i} выполняется в потоке {Task.CurrentId}");
        });

        Console.WriteLine("Цикл завершён.");
    }
}
```

**`Parallel.ForEach`** для обработки коллекции:

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

        Parallel.ForEach(numbers, number =>
        {
            Console.WriteLine($"Число {number} обрабатывается в потоке {Task.CurrentId}");
        });

        Console.WriteLine("Обработка коллекции завершена.");
    }
}
```

### 5. Использование `Parallel.Invoke`

**`Parallel.Invoke`** для одновременного выполнения множества действий:

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        Parallel.Invoke(
            () => Console.WriteLine("Действие 1 выполняется..."),
            () => Console.WriteLine("Действие 2 выполняется..."),
            () => Console.WriteLine("Действие 3 выполняется...")
        );

        Console.WriteLine("Все действия выполнены.");
    }
}
```

### 6. Исключения в TPL

Если задача выбрасывает исключение, его можно поймать через **`AggregateException`**.

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        Task task = Task.Run(() =>
        {
            throw new InvalidOperationException("Ошибка в задаче!");
        });

        try
        {
            task.Wait();
        }
        catch (AggregateException ex)
        {
            foreach (var e in ex.InnerExceptions)
            {
                Console.WriteLine($"Поймано исключение: {e.Message}");
            }
        }
    }
}
```

---

## Когда использовать TPL?

1. **Параллельные вычисления**: если нужно, чтобы одна или несколько задач выполнялись одновременно.
2. **Параллельная обработка коллекций или больших объемов данных**: используйте `Parallel.For` или `Parallel.ForEach`.
3. **Асинхронная работа**: если необходимо запускать задачи в фоне и ожидать их завершения позже.
4. **Многозадачность**: если приложение должно выполнять несколько несвязанных операций одновременно.

---

## Преимущества TPL

1. **Удобство программирования**: не нужно вручную управлять потоками.
2. **Масштабируемость**: автоматически использует ресурсы многопроцессорной системы.
3. **Меньшая вероятность ошибок**: встроенные механизмы обработки исключений и синхронизации упрощают разработку.
4. **Компактный код**: меньше строк по сравнению с использованием низкоуровневых потоков.

---

## Вывод

TPL предоставляет мощный инструмент для построения параллельных и асинхронных приложений. Она значительно упрощает разработку, скрывая сложность низкоуровневого управления потоками, а также позволяет в полной мере использовать возможности современных многопроцессорных систем. Благодаря таким конструкциям, как `Task`, `Parallel.For`, и `Parallel.ForEach`, вы можете эффективно обрабатывать данные и выполнять вычисления с минимальными усилиями.
