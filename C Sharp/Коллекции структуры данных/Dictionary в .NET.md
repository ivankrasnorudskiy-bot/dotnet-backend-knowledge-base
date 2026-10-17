# Dictionary в .NET

## Предисловие

- Для ссылочных типов, которые логически идентифицируются по содержимому (например, id, поля данных), **обязательно**:
    - Переопредели `Equals`
    - Переопредели `GetHashCode`
- Если не переопределять — Dictionary будет работать только для одного и того же экземпляра объекта как ключа. Т.е поиск по dictionary не будет работать
## Пример: Без переопределения

```csharp
class Person
{
    public string Name;
    public int Age;
}

var dict = new Dictionary<Person, string>();
var p1 = new Person { Name = "Анна", Age = 30 };
var p2 = new Person { Name = "Анна", Age = 30 };

// Добавляем
dict[p1] = "First";
// Попробуем достать по другому объекту с теми же данными
bool contains = dict.ContainsKey(p2); // ❌ false!
```
### Исключения

- Если твои ключи — уникальные экземпляры (например, токены, хэндлы, act-as-identity), переопределять можно не всегда.



**Словарь (dictionary)** — это обобщенная версия Hashtable содержащая в себе объект структуры `KeyValuePair<TKey, TValue>`. Главное свойство dictionary— быстрый поиск с помощью ключей. Можно также добавлять и удалять элементы, наподобие того как это делается в `List<T>`, но без расходов производительности, связанных с необходимостью смещения последующих элементов в памяти.

На диаграмме ниже вы можете увидеть упрощенную модель dictionary. Здесь ключами словаря служат ID, такие, как: 1,2,3. Ключ в последствии трансформируется в _хэш_. В хэше создается число для ассоциации индекса с Value. После этого индекс содержит ссылку на Value. 

![dictionary diagram](https://files.bool.dev/site/blog/bd09f75c-3eba-47fc-9a6b-e3b5299ef3b3/diag.jpg)

### Требования к ключу Dictionary

Dictionary использует метод `GetHashCode()` класса Object для вычисления целого числа которое используется для поиска индекса для вставки нового значения. 

Реализовывая свой кастомный `GetHashCode()` вы должны удовлетворить следующие требования:

- Один и тот же объект должен всегда возвращать одинаковый хэш-код (Хэш-код не должен изменятся во время жизни объекта).
    
- Разные объекты могут возвращать одно и то же значение хэш-кода.
    
- Метод должен выполняться очень быстро.
    
- Он не должен генерировать эксепшенов.
    
- Он должен использовать как минимум одно поле экземпляра.
    
- Значения хэш-кода должны распределяться равномерно по всему диапазону чисел, которые может хранить int.
    

### Зачем равномерно распределять значения хэш-кода по диапазону целых чисел?

Если два ключа возвращают хэш-значения, дающие один и тот же индекс, Dictionary приходится искать ближайшее доступное свободное место для сохранения второго элемента, к тому же ему придется выполнять некоторый поиск, чтобы впоследствии извлечь требуемое значение. Это сильно влияет на производительность, Microsoft, разработала хороший алгоритм который вычисляет значение хэш-кода равномерно распределено между int.MinValue и int.MaxValue. Следовательно, это снижает угрозу с производительностью Dictionary, а значит всегда старайтесь использовать стандартный метод `GetHashCode` от Майкрософт. Более детально про Equals можно почитать в [этой](https://bool.dev/blog/detail/equals-i-i-kak-rabotaet-sravnenie-tipov-v-c) статье.

Поскольку разные объекты ключа могут возвращать один и тот же хэш-код, метод Equals() используется при сравнении ключей словаря. Словарь проверяет два ключа А и В на эквивалентность, вызывая A.Equals(В)

### Insert 

Если мы обратимся к исходному коду словаря, то у видим что словаря есть один очень важный field `private int[] buckets;` который используется в словаре для быстрой вставки и поиска значений в словаре.

![dictionary source code](https://files.bool.dev/site/blog/bd09f75c-3eba-47fc-9a6b-e3b5299ef3b3/buck.jpg)

Рассмотрим подробнее как происходит вставка нового значения в Dictionary:

При добавлении элемента вычисляется хэш-код Key объекта и формируется значение currentBucket'a на основании этого хэш-кода

```cs
int hashCode = comparer.GetHashCode(key) & 0x7FFFFFFF;
int targetBucket = hashCode % buckets.Length;
```

В конце присваиваются значения новосозданному объекту

```cs
entries[index].hashCode = hashCode;
entries[index].next = buckets[targetBucket];
entries[index].key = key;
entries[index].value = value;
buckets[targetBucket] = index;
version++;
```

Схематически это будет Выглядить следующим образом:

![insert](https://files.bool.dev/site/blog/bd09f75c-3eba-47fc-9a6b-e3b5299ef3b3/insert.png)

Если в buckets уже есть элемент с bucketNum, новый элемент добавляется в коллекцию, а индекс сохраняется в buckets, а индекс старого элемента в его поле next, сематически это выглядит вот так:

![incert 2](https://files.bool.dev/site/blog/bd09f75c-3eba-47fc-9a6b-e3b5299ef3b3/insert2.png)

### Remove

Удаление со словаря представлено следующим кодом:

```cs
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

Как мы видим при удаленимы удаляем содержимое ячеек значениями по умолчанию, меняем указатели next  других элементов при неоходимости и сохраняем индекс этого элемента во внутреннее поле freeList, а старое в поле next. Таким образом, при добавлении нового элемента мы можем повторно использовать такие свободные ячейки:

![remove dictionary schema](https://files.bool.dev/site/blog/bd09f75c-3eba-47fc-9a6b-e3b5299ef3b3/remove.png)

Помните, что при очистке Dictionary, (метод Clear) его внутренний размер не изменяется. То есть, потенциально, вы можете тратить место. 

Исходя из того что мы узнали давайте рассмотрим несколько примеров что я написал.

Первый пример когда в качестве ключа служит структура (для наглядности примера я переопределил метод GetHashCode который теперь всегда будет возвращать 0):

```cs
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

```cs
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

