# ref, out, in и ref readonly

Обычно метод получает копию значения аргумента. Передача по ссылке даёт доступ к месту хранения переменной. У модификаторов разные обещания вызывающему коду.

| Модификатор параметра | Что обязан сделать вызывающий код | Что может делать метод |
| --- | --- | --- |
| `ref` | Инициализировать переменную и передать её с `ref` | Читать и изменять значение |
| `out` | Передать место для результата, в том числе через `out var` | Присвоить значение до нормального возврата. После присваивания его можно читать |
| `in` | Передать значение; в обычном вызове `in` можно опустить | Читать через ссылку. Для выражения компилятор может создать временную переменную |
| `ref readonly` (параметр, C# 12+) | Для переменной явно указать `in` или `ref`, чтобы выразить намерение и избежать предупреждения | Читать по ссылке без права присвоить новое значение |

```csharp
int stock = 5;
bool reserved = TryReserve(ref stock, 2, out int remaining);
Console.WriteLine($"{reserved}, {remaining}, {stock}"); // True, 3, 3

static bool TryReserve(ref int stock, int count, out int remaining)
{
    if (count <= 0 || count > stock)
    {
        remaining = stock;
        return false;
    }

    stock -= count;
    remaining = stock;
    return true;
}
```

`ref readonly` используется и для **возврата** ссылки только для чтения. Например, метод может вернуть ссылку на элемент массива. Ссылку на собственную локальную переменную вернуть нельзя: её время жизни заканчивается с вызовом.

```csharp
var lines = new[] { new OrderLine(12, 2) };
ref readonly OrderLine first = ref First(lines);
Console.WriteLine(Total(in first)); // 24
lines[0] = new OrderLine(12, 3);
Console.WriteLine(Total(in first)); // 36

static ref readonly OrderLine First(OrderLine[] items) => ref items[0];
static int Total(in OrderLine line) => line.Price * line.Quantity;
readonly record struct OrderLine(int Price, int Quantity);
```

Переменная `first` ссылается на тот же элемент массива, поэтому видит замену через `lines[0]`. Изменить элемент через саму ссылку `first` нельзя.

Для большой структуры `in` может сэкономить копирование. У изменяемой структуры вызов метода, который не помечен `readonly`, через такую ссылку может вызвать защитное копирование. Для маленького `int` в примере `ref` нужен ради изменения остатка. [Передача параметров в C#](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/method-parameters)
