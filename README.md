🧮 Prime Numbers Using SQL (CTE + GROUP_CONCAT)
📌 About the Project

This query was asked in a technical interview —

“Write a SQL query to print all prime numbers ≤ 1000 in a single line separated by ‘&’.”

I solved it using CTE (Common Table Expression) with recursive logic, a self join to remove non-primes, and GROUP_CONCAT() to format the final output.

💻 Query
WITH RECURSIVE numbers AS (
  SELECT 2 AS n
  UNION ALL
  SELECT n + 1 FROM numbers WHERE n + 1 <= 1000
)
SELECT GROUP_CONCAT(n ORDER BY n SEPARATOR '&') AS primes
FROM numbers
WHERE n NOT IN (
  SELECT A.n
  FROM numbers A
  JOIN numbers B
    ON A.n > B.n
   AND A.n % B.n = 0
);

⚙️ How It Works

Recursive CTE: Generates numbers from 2 to 1000.

Modulo (%) Check: Finds numbers divisible by smaller numbers.

NOT IN Clause: Removes all non-prime numbers.

GROUP_CONCAT: Joins all prime numbers in one line separated by &.

🧠 Output Example
2&3&5&7&11&13&17&19&23&29&...

🚀 Keywords

SQL · CTE · GROUP_CONCAT · Prime Numbers · Interview Question · Self Join · Problem Solving
