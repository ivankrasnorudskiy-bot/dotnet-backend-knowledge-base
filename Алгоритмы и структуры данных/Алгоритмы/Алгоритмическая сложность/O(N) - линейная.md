#### O(N) - линейная

Рассмотрим пример переворота списка за O(N) по памяти и O(N) по времени

```csharp
using System.Collections.Generic;

public static int[] Reverse(IEnumerable<int> numbers)
{
    // Создаем двустороннюю очередь (аналог deque)
    LinkedList<int> deque = new LinkedList<int>();
    
    // O(n) итераций, добавление в начало за O(1)
    foreach (int num in numbers)
    {
        deque.AddFirst(num);
    }
    
    // Конвертация в массив за O(n)
    int[] result = new int[deque.Count];
    deque.CopyTo(result, 0);
    
    return result;
}
```

Временная сложность:

- Создание deque([]) — O(1).
    
- Цикл for num in numbers выполняется N раз.
    
    - appendleft(num) в deque работает за O(1) (в отличие от списка, где вставка в начало — O(N)).
        
    - Всего O(N) * O(1) = O(N).
        
- list(result)
    
    - deque конвертируется в список путём копирования всех N элементов.
        
    - Работает за O(N).
        

Итоговая временная сложность:

O(1) + O(N) + O(N) = O(N)

Пространственная сложность:

- result (deque) хранит N элементов → O(N).
    
- Возвращаемый список list(result) требует ещё O(N) памяти.
    

Итоговая пространственная сложность:

O(N) + O(N) = O(N)