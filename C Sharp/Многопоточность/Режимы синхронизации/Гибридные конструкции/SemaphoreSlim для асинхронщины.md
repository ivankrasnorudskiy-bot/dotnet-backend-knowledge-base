# SemaphoreSlim для асинхронщины

Блокировки популярны, но при удержании в течение долгого времени они создают серьезные проблемы с масштабированием. Было бы очень полезно иметь асинхронные конструкции синхронизации, в которых ваш код сообщает о том, что он хочет получить блокировку. Если получить ее не удалось, он просто возвращает управление для выполнения другой работы (вместо блокирования на неопределенное время). Затем, когда блокировка станет доступной, выполнение кода возобновляется, и он может получить доступ к ресурсу, защищенному блокировкой. Эта идея появилась у меня в процессе решения серьезных проблем масштабируемости  у одного из наших клиентов. Затем я продал патентные права Microsoft. В 2009 году  Патентное управление выдало патент номер 7 603 502.  

Класс SemaphoreSlim реализует эту идею в своем методе WaitAsync. Сигнатура  
самой сложной перегруженной версии этого метода выглядит так:  

```csharp
public Task<Boolean> WaitAsync(Int32 millisecondsTimeout,  
CancellationToken cancellationToken);  
С ней вы можете синхронизировать доступ к ресурсу в асинхронном режиме  
(то есть без блокирования каких-либо потоков).  
private static async Task  
AccessResourceViaAsyncSynchronization(SemaphoreSlim asyncLock) {  
// TODO: Разместите здесь любой код на ваше усмотрение...  
await asyncLock.WaitAsync(); // Запрос монопольного доступа к ресурсу.  
// Когда управление попадает в эту точку, мы знаем, что никакой другой  
// поток не обращается к ресурсу.  
// TODO: Работа с ресурсом (в монопольном режиме)...  
// Завершив работу с ресурсом, снимаем блокировку, чтобы ресурс  
// стал доступным для других потоков.  
asyncLock.Release();  
// TODO: Разместите здесь любой код на ваше усмотрение...  
}
```
Метод WaitAsync класса SemaphoreSlim чрезвычайно полезен, но, конечно, он  
реализует семантику семафора. Обычно объект SemaphoreSlim создается со счетчиком 1, что обеспечивает взаимоисключающий доступ к защищаемому ресурсу.  
Таким образом, реализуемое поведение сходно с тем, которое достигается при  
использовании Monitor — не считая того, что SemaphoreSlim не предоставляет  
семантики рекурсии и владения потоками (впрочем, это хорошо).  
А что делать с семантикой чтения/записи? В .NET Framework входит класс  
ConcurrentExclusiveSchedulerPair, который выглядит примерно так:  

```csharp
public class ConcurrentExclusiveSchedulerPair {  
public ConcurrentExclusiveSchedulerPair();  
public TaskScheduler ExclusiveScheduler { get; }  
public TaskScheduler ConcurrentScheduler { get; }  
// Другие методы не показаны  
}
```

Экземпляр этого класса содержит два объекта TaskScheduler, которые совместно реализуют семантику чтения/записи при планировании заданий. Все задания, запланированные с использованием ExclusiveScheduler, выполняются по  
одному — при отсутствии выполняемых задач, запланированных с использованием  
ConcurrentScheduler. И конечно, все задачи, запланированные с использованием  
ConcurrentScheduler, могут выполняться одновременно — при отсутствии выполняемых заданий, запланированных ExclusiveScheduler. 
Пример использования класса ConcurrentExclusiveSchedulerPair представлен ниже:  

```csharp
private static void ConcurrentExclusiveSchedulerDemo() {  
var cesp = new ConcurrentExclusiveSchedulerPair();  
var tfExclusive = new TaskFactory(cesp.ExclusiveScheduler);  
var tfConcurrent = new TaskFactory(cesp.ConcurrentScheduler);  
for (Int32 operation = 0; operation < 5; operation++) {  
var exclusive = operation < 2; // Для демонстрации создаются  
// 2 монопольных и 3 параллельных задания  
(exclusive ? tfExclusive : tfConcurrent).StartNew(() => {  
Console.WriteLine("{0} access", exclusive ? "exclusive" : "concurrent");  
// TODO: Здесь выполняется монопольная запись или параллельное чтение...  
});  
}  
}
```
