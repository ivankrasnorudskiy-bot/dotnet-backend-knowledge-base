#officer

# Исключения в C#

Когда код выбрасывает исключение через `throw`, CLR ищет подходящий `catch`. Поиск идёт от текущего блока `try` к внешним обработчикам. При выходе из пройденных областей выполняются их блоки `finally`, поэтому ресурс в `using` освобождается и при исключении. [Обработка исключений в C#](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/exception-handling-statements)

## Иерархия `catch`

У одного блока `try` обработчики проверяются **сверху вниз**. `catch (IOException)` подходит и для самого `IOException`, и для его наследников, включая `FileNotFoundException`. Если нужны разные действия, ставь частный тип первым. Когда `catch (IOException)` без фильтра стоит выше `catch (FileNotFoundException)`, компилятор выдаст **CS0160**: второй обработчик недостижим.

> [!example] Три сбоя и три обработчика
> Сбои заданы вручную, чтобы результат можно было увидеть без работы с файлами.
>
> ```csharp
> Exception[] failures =
> {
>     new FileNotFoundException(),
>     new IOException(),
>     new InvalidOperationException()
> };
>
> foreach (Exception failure in failures)
> {
>     try { throw failure; }
>     catch (FileNotFoundException) { Console.WriteLine("Файл не найден"); }
>     catch (IOException)           { Console.WriteLine("Ошибка чтения"); }
>     catch (Exception ex)          { Console.WriteLine($"Неожиданно: {ex.GetType().Name}"); }
> }
> ```
>
> Для каждого сбоя сработает ровно один обработчик. Хотя переменная `failure` объявлена как `Exception`, выбор идёт по фактическому типу исключения.

Фильтр `when` добавляет условие. Например, `catch (HttpRequestException ex) when (ex.StatusCode == HttpStatusCode.NotFound)` обработает только HTTP 404. При другом статусе CLR продолжит искать обработчик. Фильтр вычисляется во время поиска, до раскрутки стека.

## `throw;` и `throw ex;`

Внутри `catch` **`throw;`** передаёт исключение дальше и сохраняет исходный стек. **`throw ex;`** выбрасывает тот же объект заново с текущего места. Начало стека сдвигается на строку повторного выброса, и первоначальный метод может пропасть из трассировки. Анализатор .NET помечает такой перехват правилом [CA2200](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca2200).

> [!example] Где на самом деле сломалось чтение заказа
> ```csharp
> using System.Runtime.CompilerServices;
>
> foreach (bool preserveStack in new[] { true, false })
> {
>     Console.WriteLine(preserveStack ? "throw;" : "throw ex;");
>     try { Orders.Read(preserveStack); }
>     catch (InvalidOperationException ex) { Console.WriteLine(ex.StackTrace); }
> }
>
> static class Orders
> {
>     [MethodImpl(MethodImplOptions.NoInlining)]
>     public static void Read(bool preserveStack)
>     {
>         try { ReadFromStore(); }
>         catch (InvalidOperationException ex)
>         {
>             if (preserveStack)
>                 throw;
>
>             throw ex; // Намеренно портим стек для сравнения.
>         }
>     }
>
>     [MethodImpl(MethodImplOptions.NoInlining)]
>     private static void ReadFromStore() =>
>         throw new InvalidOperationException("Не удалось прочитать заказ");
> }
> ```
>
> После `throw;` в стеке видна цепочка `ReadFromStore → Read → вызывающий код`. После `throw ex;` первым идёт `Read`. Атрибут `NoInlining` сохраняет отдельные кадры методов для демонстрации.

Если на границе слоя нужно выбросить исключение с понятным для вызывающего кода смыслом, передай причину как `InnerException`, например `throw new OrderLoadException("Не удалось загрузить заказ", ex);`.

## Исключение из `Task` ловится там, где её ожидают

Исключение внутри `async Task` сохраняется в задаче. Если `try/catch` охватывает только запуск, он не обработает сбой этой задачи. Чтобы обработать его, помести **`await` внутрь `try`**. [Исключения в асинхронном коде](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/#handle-exceptions-in-asynchronous-code)

> [!example] Запустили чтение, поймали ошибку при ожидании
> ```csharp
> Task pending = LoadOrderAsync();
> Console.WriteLine("Задача получена");
>
> try
> {
>     await pending;
> }
> catch (InvalidOperationException ex)
> {
>     Console.WriteLine(ex.Message); // Заказ не загрузился
> }
>
> static async Task LoadOrderAsync()
> {
>     await Task.Yield();
>     throw new InvalidOperationException("Заказ не загрузился");
> }
> ```
>
> Первая строка вывода — «Задача получена». После неё `await` поднимает исключение, и `catch` печатает причину.

## Где обрабатывать исключение

Лови исключение там, где можешь принять решение. Если файл настроек необязательный, `FileNotFoundException` можно обработать чтением значений по умолчанию. При сбое доступа к существующему файлу вызывающей стороне нужна причина ошибки.

В HTTP API неожиданные сбои удобно обрабатывать в одном месте: записать исключение со стеком в журнал и вернуть клиенту 500 без внутренних подробностей. Ожидаемые исходы, например отсутствие заказа, можно выразить прямо в контракте операции.
