# My SQL Copy-Paste Cheat Sheet

## How SQL Reads Every Query (The Visual Funnel)
1. `FROM`       -> Opens the spreadsheet table
2. `INNER JOIN` -> Glues a second table onto it (only if needed)
3. `WHERE`      -> Filters out rows you don't want
4. `GROUP BY`   -> Stacks matching rows into piles
5. `SELECT`     -> Picks which columns or counts to show
6. `ORDER BY`   -> Sorts the final list (`DESC` = biggest on top)

---

## Template 1: View & Filter Rows (`SELECT` + `WHERE`)
```sql
SELECT [column_1], [column_2]
FROM [table_name]
WHERE [column_name] = '[exact_text]';
```

## Template 2: Count & Rank Piles (`COUNT` + `GROUP BY` + `ORDER BY`)
```sql
SELECT [category_column], COUNT(*) AS [total_count]
FROM [table_name]
WHERE [filter_column] = '[exact_text]'
GROUP BY [category_column]
ORDER BY [total_count] DESC;
```

## Template 3: Glue Two Tables Together (`FROM — JOIN — ON`)
*Use only when the columns you need live in two separate tables.*
```sql
SELECT *
FROM [table_1]
INNER JOIN [table_2] ON [table_1].[matching_id] = [table_2].[matching_id];
```
