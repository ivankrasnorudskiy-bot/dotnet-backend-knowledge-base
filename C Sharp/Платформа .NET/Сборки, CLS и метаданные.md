# Сборки, CLS и метаданные

Сборка — единица, в которой .NET распространяет и загружает код. В обычной библиотеке DLL есть тела методов и метаданные: определения типов, сигнатуры методов и ссылки на используемые типы. Манифест входит в метаданные и описывает саму сборку, в том числе её имя, версию и ссылки на другие сборки.

## Как узнать, откуда взялся тип

```csharp
var type = typeof(Invoice);
Console.WriteLine(type.Assembly == typeof(InvoiceLine).Assembly); // True
Console.WriteLine(type.GetProperty("Number")!.PropertyType.Name); // String

record Invoice(string Number);
record InvoiceLine(int Quantity);
```

Оба типа объявлены в одной программе. Через reflection среда может найти описание свойства `Number`, даже если ни одного счёта ещё не создали. Если код использует тип из другой библиотеки, загрузчику нужна подходящая зависимость. В современном .NET в разрешении сборок участвует `AssemblyLoadContext`.

**CTS и CLS.** CTS задаёт общую систему типов .NET. CLS описывает набор правил для публичного API, которым должны суметь воспользоваться разные языки .NET. Например, `uint` допустим в C# и в CTS, но публичный метод с параметром `uint` не является CLS-совместимым. Для внутренней переменной такого ограничения у CLS нет. [Манифест сборки](https://learn.microsoft.com/en-us/dotnet/standard/assembly/manifest) · [CLS и межъязыковая совместимость](https://learn.microsoft.com/en-us/dotnet/standard/language-independence)
