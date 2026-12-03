Рост `n log n` возникает, когда на каждом из примерно `log n` уровней выполняется суммарно порядка `n` операций. Например, сортировка слиянием делит массив пополам, а затем на каждом уровне сливает отсортированные части за линейное время.

## Пример на C# — быстрая сортировка

Выберем опорное значение и распределим элементы по трём группам: меньше, равно и больше него. Рекурсивно сортируем две крайние группы. Для `[3, 1, 2, 1]` опорным значением будет 2, а группы получатся `[1, 1]`, `[2]` и `[3]`.

```csharp
int[] values = { 3, 1, 4, 1, 5, 9, 2, 6, 5 };
Console.WriteLine(string.Join(", ", QuickSort(values))); // 1, 1, 2, 3, 4, 5, 5, 6, 9

static int[] QuickSort(int[] values)
{
    if (values.Length < 2)
        return values;

    int pivot = values[values.Length / 2];
    var smaller = new List<int>();
    var equal = new List<int>();
    var larger = new List<int>();
    foreach (int value in values)
    {
        if (value < pivot)
            smaller.Add(value);
        else if (value > pivot)
            larger.Add(value);
        else
            equal.Add(value);
    }

    return QuickSort(smaller.ToArray())
        .Concat(equal)
        .Concat(QuickSort(larger.ToArray()))
        .ToArray();
}
```

При сбалансированных разбиениях глубина рекурсии порядка `log n`, а распределение элементов и сборка результата требуют суммарно `O(n)` работы на уровне. Получаем `O(n log n)`. Если опорным значением каждый раз оказывается крайнее по величине, следующая часть может иметь размер `n − 1`. В худшем случае время быстрой сортировки — `O(n²)`. Выбор элемента из середины массива сам по себе не гарантирует равных частей.
