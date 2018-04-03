## SELECT Syntax
### MySQL
```
SELECT
    [LIMIT count]
    select_expr [, select_expr ...]
    [FROM table_references]
    [WHERE where_condition]
```
### SQL Server
```
SELECT
    [TOP count | TOP (count)]
    select_expr [, select_expr ...]
    [FROM table_references]
    [WHERE where_condition]
```
* Each select_expr indicates a column that you want to retrieve. There must be at least one select_expr. 
* table_references indicates the table or tables from which to retrieve rows. 
* The `WHERE` clause, if given, indicates the condition or conditions that rows must satisfy to be selected. where_condition is an expression that evaluates to true for each row to be selected. The statement selects all rows if there is no `WHERE` clause.
* A select list consisting only of a single unqualified * is currently not supported.
* A select_expr can be given an alias using AS alias_name. The alias is used as the expression's column name and can be used in GROUP BY, ORDER BY, or HAVING clauses.