# Устройство Dictionary в .NET

## Предисловие

- Для ссылочных типов, которые логически идентифицируются по содержимому (например, id, поля данных), **обязательно**:
    - Переопредели `Equals`
    - Переопредели `GetHashCode`
- Если не переопределять — Dictionary будет работать только для одного и того же экземпляра объекта как ключа. Т.е поиск по dictionary не будет работать

## Пример: Без переопределения

> [!example] Сценарий
> ```csharp
> class Person
> {
>     public string Name;
>     public int Age;
> }
>
> var dict = new Dictionary<Person, string>();
> var p1 = new Person { Name = "Анна", Age = 30 };
> var p2 = new Person { Name = "Анна", Age = 30 };
>
> // Добавляем
> dict[p1] = "First";
> // Попробуем достать по другому объекту с теми же данными
> bool contains = dict.ContainsKey(p2); // ❌ false!
> ```

### Исключения

- Если твои ключи — уникальные экземпляры (например, токены, хэндлы, act-as-identity), переопределять можно не всегда.

**Словарь (dictionary)** — это обобщенная версия Hashtable содержащая в себе объект структуры `KeyValuePair<TKey, TValue>`. Главное свойство dictionary— быстрый поиск с помощью ключей. Можно также добавлять и удалять элементы, наподобие того как это делается в `List<T>`, но без расходов производительности, связанных с необходимостью смещения последующих элементов в памяти.

По хешу ключа словарь выбирает корзину. Корзина ведёт к первой записи. Если её ключ отличается от искомого, словарь продолжает поиск по цепочке записей этой корзины. Эта цепочка позволяет обрабатывать коллизии.

```mermaid
flowchart LR
    KEY["Ключ"] --> HASH["Хеш"]
    HASH --> BUCKET["Корзина в buckets"]
    BUCKET --> ENTRY["Запись в entries"]
    ENTRY --> CHECK["Сравнение ключей"]
```

### Требования к ключу Dictionary

Dictionary использует метод `GetHashCode()` класса Object для вычисления целого числа которое используется для поиска индекса для вставки нового значения. 

Реализовывая свой кастомный `GetHashCode()` вы должны удовлетворить следующие требования:

- Один и тот же объект должен всегда возвращать одинаковый хэш-код (Хэш-код не должен изменятся во время жизни объекта).
    
- Разные объекты могут возвращать одно и то же значение хэш-кода.
    
- Метод должен выполняться очень быстро.
    
- Он не должен генерировать эксепшенов.
    
- Он должен использовать как минимум одно поле экземпляра.
    
- Значения хэш-кода должны распределяться равномерно по всему диапазону чисел, которые может хранить int.
    
### Коллизии в Dictionary

**Коллизия хеш-кодов** возникает, когда два разных ключа дают одинаковый хеш. **Коллизия корзин** возможна и при разных хешах: диапазон хешей шире массива корзин, поэтому разные хеши могут попасть в один индекс. Например, при семи корзинах хеши 17 и 24 дают остаток 3. Именно такую цепочку показывает схема вставки ниже.

В `Dictionary` корзина указывает на первую запись. При поиске словарь проверяет хеш текущей записи и, если он совпал, сравнивает сами ключи через `Equals`. Пока совпадения нет, он идёт к следующей записи по `next`. Разные ключи могут храниться в одной корзине, даже если у них совпал хеш. Если в одной корзине накопится много записей, поиск по цепочке в худшем случае займёт `O(n)`.

[Коллизии — заметка в Obsidian](obsidian://open?file=C%20Sharp%2F%D0%9A%D0%BE%D0%BB%D0%BB%D0%B5%D0%BA%D1%86%D0%B8%D0%B8%20%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D1%8B%20%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85%2F%D0%9A%D0%BE%D0%BB%D0%BB%D0%B8%D0%B7%D0%B8%D0%B8.md) · [Подробнее о контракте сравнения](https://bool.dev/blog/detail/equals-i-i-kak-rabotaet-sravnenie-tipov-v-c).

### Insert 

Для вставки нужны два массива. В **buckets** хранится индекс головы цепочки каждой корзины, в **entries** — сами записи и индексы следующих записей. Ниже поля показаны в обозначениях из фрагментов кода этой заметки.

```csharp
private int[] buckets;   // Голова цепочки для каждой корзины.
private Entry[] entries; // Записи: hashCode, next, key, value.
```

> [!note] Индексы на схемах
> Схемы используют обозначения из приведённых ниже фрагментов кода: индекс записи хранится как есть, а `-1` означает пустую корзину или конец цепочки. В реализации .NET 10 корзина хранит индекс головы цепочки плюс один. Для пустой корзины используется `0`. [Исходный код Dictionary в .NET 10](https://github.com/dotnet/runtime/blob/v10.0.0/src/libraries/System.Private.CoreLib/src/System/Collections/Generic/Dictionary.cs)

Рассмотрим подробнее как происходит вставка нового значения в Dictionary:

При добавлении элемента вычисляется хэш-код Key объекта и формируется значение currentBucket'a на основании этого хэш-кода

```csharp
int hashCode = comparer.GetHashCode(key) & 0x7FFFFFFF;
int targetBucket = hashCode % buckets.Length;
```

В конце присваиваются значения новосозданному объекту

```csharp
entries[index].hashCode = hashCode;
entries[index].next = buckets[targetBucket];
entries[index].key = key;
entries[index].value = value;
buckets[targetBucket] = index;
version++;
```

При вставке ключа 17 в пустую корзину 3 новая запись получает индекс 0 и становится головой цепочки.

```mermaid
flowchart LR
    EMPTY["До: buckets[3] = -1"]
    HEAD["После: buckets[3] = 0"]
    ENTRY["entries[0]: ключ 17, next = -1"]
    EMPTY -.-> HEAD
    HEAD --> ENTRY
```

Если ключ 24 попадает в ту же корзину, новая запись с индексом 1 становится её головой. Поле `next` новой записи указывает на прежнюю голову, запись с индексом 0.

```mermaid
flowchart LR
    HEAD["buckets[3] = 1"] --> NEW["entries[1]: ключ 24, next = 0"]
    NEW --> OLD["entries[0]: ключ 17, next = -1"]
```

### Remove

Удаление со словаря представлено следующим кодом:

```csharp
public bool Remove(TKey key)
        {
            if (key == null)
            {
                ThrowHelper.ThrowArgumentNullException(ExceptionArgument.key);
            }

            if (buckets != null)
            {
                int hashCode = comparer.GetHashCode(key) & 0x7FFFFFFF;
                int bucket = hashCode % buckets.Length;
                int last = -1;
                for (int i = buckets[bucket]; i >= 0; last = i, i = entries[i].next)
                {
                    if (entries[i].hashCode == hashCode && comparer.Equals(entries[i].key, key))
                    {
                        if (last < 0)
                        {
                            buckets[bucket] = entries[i].next;
                        }
                        else
                        {
                            entries[last].next = entries[i].next;
                        }
                        entries[i].hashCode = -1;
                        entries[i].next = freeList;
                        entries[i].key = default(TKey);
                        entries[i].value = default(TValue);
                        freeList = i;
                        freeCount++;
                        version++;
                        return true;
                    }
                }
            }
            return false;
        }
```

При удалении ключа 24 предыдущая запись начинает ссылаться на следующую, минуя удалённую. Освободившаяся запись добавляется в список `freeList`. Её место можно использовать при следующей вставке.

```mermaid
flowchart TB
    subgraph BEFORE["До удаления ключа 24"]
        direction LR
        B0["buckets[3] = 2"] --> B2["entries[2]: ключ 31"] --> B1["entries[1]: ключ 24"] --> BE["entries[0]: ключ 17"]
    end
    subgraph AFTER["После удаления"]
        direction LR
        A0["buckets[3] = 2"] --> A2["entries[2]: ключ 31, next = 0"] --> AE["entries[0]: ключ 17"]
        FREE["freeList = 1"] --> SLOT["entries[1]: свободная запись"]
    end
```

Помните, что при очистке Dictionary, (метод Clear) его внутренний размер не изменяется. То есть, потенциально, вы можете тратить место. 

Исходя из того что мы узнали давайте рассмотрим несколько примеров что я написал.

Первый пример когда в качестве ключа служит структура (для наглядности примера я переопределил метод GetHashCode который теперь всегда будет возвращать 0):

```csharp
  class Program
    {
        static void Main(string[] args)
        {
            var dictionary = new Dictionary<MyStruct, string>();
            var str = new MyStruct
            {
                Value = 1
            };
            var str2 = new MyStruct
            {
                Value = 2
            };
            dictionary[str] = "record 1";
            dictionary[str2] = "record 2";
            str.Value = 3;
            dictionary[str] = "record 3";

            foreach (var pair in dictionary)
            {
                Console.WriteLine($"{pair.Key} {pair.Value}");
            }

            Console.ReadKey();
        }
    }

    struct MyStruct
    {
        public int Value { get; set; }

        public override int GetHashCode()
        {
            return 0;
        }
    }
```

Что будет выведено в результате на экран?

```
console.MyStruct record 1
console.MyStruct record 2
console.MyStruct record 3
```

Мы получим 3 записи, почему?

Давайте вспомним как работает Equals в структурах. Он сравнив значения всех свойств увидел что несмотря на то что str не менялась, а только изменилась str.Value определил что это другая структура и записал ее новым элементом словаря.

Теперь давайте рассмотрим другой пример, когда в качестве ключа используется класс:

```csharp
class Program
    {
        static void Main(string[] args)
        {
            var dictionary = new Dictionary<MyClass, string>();
            var str = new MyClass
            {
                Value = 1
            };
            var str2 = new MyClass
            {
                Value = 2
            };
            dictionary[str] = "record 1";
            dictionary[str2] = "record 2";
            str.Value = 3;
            dictionary[str] = "record 3";

            foreach (var pair in dictionary)
            {
                Console.WriteLine($"{pair.Key} {pair.Value}");
            }

            Console.ReadKey();
        }
    }

    class MyClass
    {
        public int Value { get; set; }

        public override int GetHashCode()
        {
            return 0;
        }
    }
```

В этот раз очевидно будет выведено всего 2 записи

```
console.MyClass record 3
console.MyClass record 2
```

Почему так произошло?

Класс это ссылочный тип, следовательно тот факт что мы изменили Value в классе, никак не влияет при его проверке методом Equals
