**Когда применять.** Нужно найти минимальное число переходов в графе, где каждый переход стоит одинаково. Очередь обрабатывает вершины слоями по расстоянию от старта.

## Сколько дорог от 0 до 3?

Из 0 можно попасть в 1 и 2 за один шаг. Из 1 есть дорога в 3, из 2 — в 4, а из 4 — тоже в 3. Первый путь до 3 занимает два шага. Более длинный маршрут через 4 уже не улучшит ответ.

```csharp
int[][] roads = { new[] { 1, 2 }, new[] { 3 }, new[] { 4 }, Array.Empty<int>(), new[] { 3 } };
Console.WriteLine(ShortestDistance(roads, 0, 3)); // 2

static int ShortestDistance(int[][] neighbors, int start, int target)
{
    var distance = new int[neighbors.Length];
    Array.Fill(distance, -1);
    var queue = new Queue<int>();
    distance[start] = 0;
    queue.Enqueue(start);

    while (queue.Count > 0)
    {
        int current = queue.Dequeue();
        if (current == target)
            return distance[current];

        foreach (int next in neighbors[current])
        {
            if (distance[next] >= 0)
                continue;
            distance[next] = distance[current] + 1;
            queue.Enqueue(next);
        }
    }

    return -1;
}
```

Значение `-1` означает, что пути нет. При совпадении старта и цели ответ равен нулю. Для списка смежности время в худшем случае `O(V + E)`, дополнительная память `O(V)`.
