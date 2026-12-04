#officer

Нотация Big O задаёт асимптотическую верхнюю границу роста затрат при увеличении входа. В таблицах собраны оценки для поиска, сортировки, операций со структурами данных и представлений графа. В примерах ниже отдельно подсчитаны шаги одиночных и вложенных циклов.

[Источник обзорных таблиц — Big-O Cheat Sheet Эрика Роуэлла](https://www.bigocheatsheet.com/)

- [[Алгоритмическая сложность]] — классы роста от константного до факториального с примерами на C#.

![](https://habrastorage.org/r/w1560/getpro/habr/post_images/3da/386/eed/3da386eed54c16ff73b647b383aea085.png)  


#### Поиск

  
![](https://habrastorage.org/r/w1560/getpro/habr/post_images/f54/446/a54/f54446a54f3d52d20e95ba5c5495644f.png)  


#### Сортировка

  
![](https://habrastorage.org/r/w1560/getpro/habr/post_images/b91/1bc/ca9/b911bcca9ca9f9d8b0fa781a49118553.png)  


#### Структуры данных

  
![](https://habrastorage.org/r/w1560/getpro/habr/post_images/9a5/f72/788/9a5f72788d9e0e5ac0d0e585e3b3632f.png)  


#### Кучи

  
![](https://habrastorage.org/r/w1560/getpro/habr/post_images/373/6d4/4e7/3736d44e79e3bf542e2a847bbedcf86d.png)  


#### Представление графов

  
Пусть дан граф с |V| вершинами и |E| ребрами, тогда  

![](https://habrastorage.org/r/w1560/getpro/habr/post_images/2da/7ae/feb/2da7aefeb058082fd3eaf1599f9500f8.png)  


#### Нотация асимптотического роста

  
![](https://habrastorage.org/r/w1560/getpro/habr/post_images/fd0/c1c/9ed/fd0c1c9ed7d949c2cd258b45302016ca.png)  


1. `O(g(n))` задаёт асимптотическую верхнюю границу, `Ω(g(n))` — нижнюю. Оценка `Θ(g(n))` ограничивает рост с обеих сторон с точностью до постоянных множителей.
2. Уточняйте, какую величину оцениваете. Например, линейный поиск находит первый элемент за `Θ(1)`, а в худшем случае проверяет весь массив за `Θ(n)`. Верхнюю границу можно записать для каждого из этих случаев.

  
Сравнение скорости роста при разных размерах входа

![](https://habrastorage.org/r/w1560/getpro/habr/post_images/17c/a73/d8d/17ca73d8dad367e1a60e3e20281e9d6d.png)  


#### График роста O — большое

  
![](https://habrastorage.org/r/w1560/getpro/habr/post_images/195/e1f/6a1/195e1f6a1379554ca9025338301a78ed.png)

### Как считать сложность?

1. Игнорируем константы

    - O(2N) → O(N)

    - O(5N + 10) → O(N)

2. Берём самое быстро растущее слагаемое

    - O(N + N²) → O(N²)

    - O(N log N + N) → O(N log N)

3. Во вложенных циклах посчитаем пары индексов. Для каждого из трёх значений `i` внутренний цикл перебирает все три значения `j`.

```csharp
const int n = 3;
long pairs = 0;
for (int i = 0; i < n; i++)
{
    for (int j = 0; j < n; j++)
        pairs++;
}
Console.WriteLine(pairs); // 9
```

Всего `n · n` шагов, время `Θ(n²)`.

4. Для последовательных циклов складываем число шагов.

```csharp
const int n = 3;
long steps = 0;
for (int i = 0; i < n; i++)
    steps++;
for (int j = 0; j < n; j++)
    steps++;
Console.WriteLine(steps); // 6
```

Два прохода дают `2n` шагов, время `Θ(n)`.
