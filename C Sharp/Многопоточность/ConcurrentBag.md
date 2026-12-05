# ConcurrentBag

`ConcurrentBag<T>` — потокобезопасная коллекция из `System.Collections.Concurrent`. Несколько потоков могут добавлять и забирать элементы. Коллекция допускает дубликаты и подходит, когда порядок элементов не важен.

Например, несколько потоков проверяют расширения файлов и складывают имена с неподходящим расширением в одну коллекцию. После проверки можно забрать результаты в любом порядке.

## Как устроена

В .NET 10 у потоков, добавляющих элементы, есть локальные двусторонние очереди. `Add` кладёт элемент в очередь текущего потока. При `TryTake` поток сначала пытается взять элемент из своей очереди. Если подходящего элемента там нет, он ищет его в очередях других потоков. Это называется *work stealing*.

Локальная очередь выгодна, когда один поток и добавляет, и забирает элементы. Например, рабочий поток взял из коллекции буфер, выполнил работу и вернул его для повторного использования. [Реализация в .NET 10](https://github.com/dotnet/runtime/blob/v10.0.0/src/libraries/System.Collections.Concurrent/src/System/Collections/Concurrent/ConcurrentBag.cs)

| Метод | Что делает |
| --- | --- |
| `Add(item)` | Добавляет элемент. Повторное добавление того же значения создаёт ещё один элемент. |
| `TryTake(out item)` | Забирает один доступный элемент. При успехе возвращает `true`, а если взять нечего — `false`. |
| `TryPeek(out item)` | Читает один доступный элемент, оставляя его в коллекции. |

## Пример. Собрать результаты параллельной проверки

```csharp
using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

var invalidFiles = new ConcurrentBag<string>();
string[] files = ["orders.csv", "readme.txt", "notes.docx"];

Parallel.ForEach(files, CheckFile);

while (invalidFiles.TryTake(out string? invalidFile))
{
    Console.WriteLine(invalidFile);
}

void CheckFile(string file)
{
    if (!file.EndsWith(".csv", StringComparison.OrdinalIgnoreCase))
    {
        invalidFiles.Add(file);
    }
}
```

`Parallel.ForEach` возвращает управление после завершения всех проверок. Цикл выведет `readme.txt` и `notes.docx` в любом порядке.

## Важные уточнения

- **`TryTake` проверяет наличие и забирает элемент одной операцией.** Между проверкой `Count` или вызовом `TryPeek` и попыткой извлечения другой поток может забрать элемент.
- **`foreach` читает снимок.** Перечислитель показывает содержимое коллекции на момент своего создания. Изменения, сделанные после этого, в нём не появятся.
- **`TryTake` может вернуть `false`, пока производители ещё работают.** Чтобы ждать новые элементы, подходит `Channel<T>` для асинхронного сценария или `BlockingCollection<T>` для блокирующего. Если важен порядок добавления, подходит `ConcurrentQueue<T>`.

[ConcurrentBag в .NET](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent.concurrentbag-1?view=net-10.0) · [Снимок при перечислении](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent.concurrentbag-1.getenumerator?view=net-10.0)
