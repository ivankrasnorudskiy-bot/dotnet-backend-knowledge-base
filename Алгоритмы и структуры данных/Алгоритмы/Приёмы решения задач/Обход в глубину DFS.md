**Когда применять.** Нужно проверить достижимость вершины или исследовать компоненту связности. DFS углубляется по одному пути и возвращается к отложенным соседям с помощью стека.

## Можно ли добраться из 0 в 3?

Пусть из 0 есть дороги в 1 и 2, из 1 — обратно в 0 и дальше в 3. Кладём 0 в стек. После обработки 0 в стеке оказываются 1 и 2. Сначала проверим 2, затем вернёмся к 1 и найдём дорогу в 3. Отметка при добавлении в стек предотвращает повторный обход цикла `0 → 1 → 0`.

```csharp
int[][] roads = { new[] { 1, 2 }, new[] { 0, 3 }, Array.Empty<int>(), Array.Empty<int>() };
Console.WriteLine(CanReach(roads, 0, 3)); // True

static bool CanReach(int[][] neighbors, int start, int target)
{
    var visited = new bool[neighbors.Length];
    var pending = new Stack<int>();
    visited[start] = true;
    pending.Push(start);

    while (pending.Count > 0)
    {
        int current = pending.Pop();
        if (current == target)
            return true;

        foreach (int next in neighbors[current])
        {
            if (visited[next])
                continue;
            visited[next] = true;
            pending.Push(next);
        }
    }

    return false;
}
```

Для списка смежности время в худшем случае `O(V + E)`, дополнительная память `O(V)`. Здесь `V` — число вершин, `E` — число рёбер. Первый найденный путь может оказаться длиннее другого.
