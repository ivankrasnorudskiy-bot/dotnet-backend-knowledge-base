# Практики работы с Task

`Task` представляет операцию и её итог: успешное завершение, ошибку или отмену. У `Task<T>` при успехе также доступен результат. Задачи можно комбинировать, например дождаться нескольких запросов или обработать тот, который завершился первым.

## Дождаться всех задач через WhenAll

`Task.WhenAll` возвращает общую задачу, которая завершается после завершения всех переданных. Ошибка одной операции сама по себе не останавливает остальные. Для `Task<T>` результаты возвращаются в порядке переданных задач.

| Что произошло с переданными задачами | Статус общей задачи |
| --- | --- |
| Хотя бы одна завершилась с ошибкой | `Faulted`, даже если некоторые другие были отменены |
| Есть отменённые, ошибок нет | `Canceled` |
| Все завершились успешно | `RanToCompletion` |

В примере итог каждой операции задан заранее. Так видно, что `await` выбрасывает одно из исключений, а полную картину можно получить из `Exception` общей задачи.

```csharp
using var cts = new CancellationTokenSource();
cts.Cancel();

Task orders = Task.FromException(new InvalidOperationException("Ошибка заказов"));
Task payments = Task.FromException(new HttpRequestException("Ошибка оплаты"));
Task delivery = Task.FromCanceled(cts.Token);

Task all = Task.WhenAll(orders, payments, delivery);
try
{
    await all;
}
catch (Exception error) when (all.IsFaulted)
{
    Console.WriteLine(error.Message); // Одна из ошибок
    Console.WriteLine(all.Status);    // Faulted

    foreach (Exception failure in all.Exception!.Flatten().InnerExceptions)
        Console.WriteLine(failure.Message); // Обе ошибки
}
```

[Task.WhenAll](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task.whenall)

## Дождаться первой завершившейся задачи через WhenAny

Первый `await` возвращает саму завершившуюся задачу, даже если она завершилась с ошибкой или была отменена. Второй `await` получает её результат или выбрасывает её исключение. Остальные задачи продолжают выполняться.

```csharp
Task<int> primary = Task.FromException<int>(
    new InvalidOperationException("Основной источник недоступен"));
var backup = new TaskCompletionSource<int>(
    TaskCreationOptions.RunContinuationsAsynchronously);

Task<int> completed = await Task.WhenAny(primary, backup.Task);
try
{
    Console.WriteLine(await completed);
}
catch (InvalidOperationException error)
{
    Console.WriteLine(error.Message);
}

backup.SetResult(42); // Имитируем ответ второго источника
Console.WriteLine(await backup.Task);
```

Для сценария «первый успешный ответ» потребуется обработать неудачу и продолжить ожидание оставшихся задач. [Task.WhenAny](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task.whenany)

## Контекст продолжения и ConfigureAwait

При ожидании незавершённой задачи обычный `await` учитывает текущий `SynchronizationContext` или нестандартный `TaskScheduler`. Например, обработчик WPF может продолжить работу на потоке интерфейса и обновить элемент окна.

`ConfigureAwait(false)` позволяет продолжить без возврата в исходный контекст. Если к моменту `await` задача уже завершена, код может продолжить выполнение сразу на том же потоке. У приложения ASP.NET Core по умолчанию отсутствует контекст синхронизации, аналогичный контексту WPF. [ConfigureAwait FAQ](https://devblogs.microsoft.com/dotnet/configureawait-faq/)

## Задача, которую завершает внешний сигнал

`TaskCompletionSource<T>` полезен, когда о результате сообщает событие или колбэк. Вызывающему коду отдают `Task`, а обработчик сигнала завершает её через `TrySetResult`, `TrySetException` или `TrySetCanceled`. Методы `TrySet…` возвращают `false`, если задача уже завершилась. Это пригодится, когда одновременно могут прийти ответ и сигнал отмены.

`TaskCreationOptions.RunContinuationsAsynchronously` позволяет завершить задачу без синхронного исполнения её зарегистрированных продолжений прямо внутри колбэка.

## Исключения и async void

| Сигнатура | Где видна ошибка |
| --- | --- |
| `async Task` или `async Task<T>` | Исключение из тела метода сохраняется в задаче. Его можно обработать в `try/catch` вокруг `await`. |
| Метод возвращает `Task` без модификатора `async` | Код до возврата задачи может бросить исключение синхронно, прямо при вызове. |
| `async void` | Необработанное исключение передаётся в `SynchronizationContext`, который был активен при вызове. Если контекста нет, исключение доставляется через пул потоков и может завершить процесс. |

У вызывающей стороны `async void` нет задачи для ожидания. Обычный `try/catch` вокруг вызова такого метода его асинхронную ошибку не перехватит. Типичный случай для `async void` — обработчик события, который по сигнатуре должен возвращать `void`. Ошибки от ожидаемой операции обрабатываются внутри него.

```csharp
private async void Button_Click(object? sender, EventArgs e)
{
    try
    {
        await Task.Delay(100);
        Console.WriteLine("Готово");
    }
    catch (Exception error)
    {
        Console.WriteLine(error.Message);
    }
}
```

[Типичные ошибки с async/await](https://learn.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/common-async-bugs)

## Другие API

- `Task.FromResult(value)` создаёт завершённую задачу из готового результата, например при попадании в кэш.
- `Task.Delay(duration, token)` завершает задачу после задержки. Ожидание можно отменить.
- `await Task.Yield()` откладывает продолжение, например чтобы вернуть управление вызывающему коду. Планирование продолжения зависит от текущего контекста.
- `TaskCreationOptions.LongRunning` — подсказка планировщику для долгой синхронной работы. С планировщиком по умолчанию она приводит к запуску выделенного потока. Для обычного асинхронного ввода-вывода отдельный поток на всё время операции не требуется.
