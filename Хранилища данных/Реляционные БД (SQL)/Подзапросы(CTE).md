[[Materialized view]]
**CTE (Common Table Expression)** в SQL - это временный результирующий набор данных, который создаётся внутри одного выполнения запроса и имеет имя, за счёт чего становится удобным для ссылки в основном запросе. CTE объявляется с помощью ключевого слова `WITH` и используется для упрощения сложных запросов, повышения их читаемости, устранения повторного написания одинаковых частей кода и решения определённых задач.

### Синтаксис CTE



```sql
WITH cte_name (column1, column2, ...)
AS (
    -- подзапрос
    SELECT ...
)
SELECT ...
FROM cte_name;
```

Пример:


```sql
WITH EmployeeCTE AS (
    SELECT EmployeeID, FirstName, LastName, DepartmentID
    FROM Employees
    WHERE IsActive = 1
)
SELECT *
FROM EmployeeCTE
WHERE DepartmentID = 1;
```

В этом примере мы сначала создаём CTE под названием `EmployeeCTE`, которое содержит активных сотрудников. Затем мы используем этот CTE в основном запросе.

---

### Основные use cases (сценарии использования) CTE

1. **Разбиение сложных запросов на более читаемые части**  
    CTE помогает писать сложные SQL-запросы, разбив их на логически понятные блоки. Это делает код более удобным для чтения, отладки и сопровождения, особенно если в одном запросе используется несколько вложенных подзапросов.Пример:


```sql
   WITH ActiveOrdersCTE AS (
       SELECT OrderID, CustomerID, OrderDate
       FROM Orders
       WHERE Status = 'Active'
   ),
   TopCustomersCTE AS (
       SELECT CustomerID, COUNT(OrderID) AS OrderCount
       FROM ActiveOrdersCTE
       GROUP BY CustomerID
       HAVING COUNT(OrderID) > 5
   )
   SELECT *
   FROM TopCustomersCTE;
```

Здесь мы сначала определяем активные заказы, а затем создаём ещё одну CTE для подсчёта клиентов, сделавших больше 5 заказов.

1. **Рекурсивные запросы**  
    Одно из важных применений CTE – работа с рекурсивными запросами. Это полезно для обработки иерархий и графов, например, для структуры "сотрудник-начальник" или для работы с процессами, связанными древовидной структурой.Пример (иерархия сотрудников):


```sql
   WITH EmployeeHierarchy AS (
       SELECT EmployeeID, ManagerID, FirstName, LastName, 1 AS Level
       FROM Employees
       WHERE ManagerID IS NULL -- верхушка иерархии
       UNION ALL
       SELECT e.EmployeeID, e.ManagerID, e.FirstName, e.LastName, eh.Level + 1
       FROM Employees e
       INNER JOIN EmployeeHierarchy eh ON e.ManagerID = eh.EmployeeID
   )
   SELECT *
   FROM EmployeeHierarchy
   ORDER BY Level, ManagerID;
```

В этом примере определяется иерархия сотрудников: топ-менеджер находится на первом уровне, его подчинённые – на втором и т.д.

1. **Повторное использование промежуточных данных**  
    CTE позволяет выполнять операции, которые в дальнейшем используются несколькими частями запроса. Это сокращает повторение кода и улучшает читаемость.Пример:


```sql
   WITH HighValueOrders AS (
       SELECT OrderID, CustomerID, OrderTotal
       FROM Orders
       WHERE OrderTotal > 1000
   )
   SELECT CustomerID
   FROM HighValueOrders
   WHERE CustomerID IN (SELECT CustomerID FROM VIPCustomers);
```

1. **Улучшение производительности при доступе к агрегированным данным**  
    В случаях, когда требуется многократное использование сложного агрегата, CTE позволяет один раз вычислить данные, а затем многократно обратиться к ним. Это может повысить производительность запроса.Пример:


```sql
   WITH OrderSummaries AS (
       SELECT CustomerID, SUM(OrderTotal) AS TotalSpent
       FROM Orders
       GROUP BY CustomerID
   )
   SELECT *
   FROM OrderSummaries
   WHERE TotalSpent > 5000;
```

1. **Работа с временными данными для выборок или обновлений**  
    Иногда требуется временно сохранить результаты сложных выборок или вычислений и использовать их в запросах `UPDATE`, `DELETE` или `INSERT`.Пример (`UPDATE` с использованием CTE):


```sql
   WITH UpdatedBalances AS (
       SELECT CustomerID, Balance + 100 AS NewBalance
       FROM Customers
       WHERE Status = 'Active'
   )
   UPDATE Customers
   SET Balance = NewBalance
   FROM UpdatedBalances
   WHERE Customers.CustomerID = UpdatedBalances.CustomerID;
```

1. **Фильтрация и агрегирование данных**  
    Путём использования CTE можно предварительно фильтровать данные, а затем выполнять дополнительные операции (например, объединения, сортировку или агрегирование).Пример (выбор лучших продуктов по продажам):


```sql
   WITH ProductSales AS (
       SELECT ProductID, SUM(SaleAmount) AS TotalSales
       FROM Sales
       GROUP BY ProductID
   )
   SELECT ProductID, TotalSales
   FROM ProductSales
   WHERE TotalSales > 10000;
```

1. **Миграция от временных таблиц**  
    CTE можно использовать в ситуациях, где временные таблицы (temp tables) были ранее необходимы. Это упрощает запросы, избавляя от явного создания и управления временными таблицами.

---

### Преимущества использования CTE

- **Повышение читаемости кода**. Код с использованием CTE легче понять, так как логика делится на секции.
- **Повторное использование логики**. Подзапросы в CTE можно вызывать многократно в основном запросе.
- **Упрощение сложных вычислений**. Сложные агрегаты и вычисления можно вынести в отдельный CTE.
- **Рекурсивные запросы**. Это одно из главных преимуществ CTE, поскольку они позволяют удобным образом решать задачи обработки иерархий, которые трудно решаются обычными SQL-запросами.

---

### Ограничения CTE

1. CTE существует только в рамках выполнения одного запросa. Для сохранения результатов их нужно записывать в таблицу с помощью операций вроде `INSERT INTO`.
2. CTE не всегда более эффективны с точки зрения производительности, особенно если работают с большими объемами данных, которые могли быть лучше обработаны с помощью индексов или временных таблиц.
3. Некоторые реализации SQL (зависит от конкретной СУБД) могут накладывать ограничения на вложенность или сложность рекурсивных CTE.

CTE – мощный инструмент для SQL, который сочетает удобство использования с выражением сложной логики, особенно в работе с иерархиями, сложными фильтрациями и повторяющимися вычислениями.