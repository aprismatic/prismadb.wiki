## SELECT Syntax
### MySQL
```
SELECT
    [LIMIT count]
    select_expr [, select_expr ...]
    [from_clause]
    [join_clause]
    [WHERE where_condition]
    [order_clause]

select_expr:
    expression [[AS] alias]

from_clause:
    FROM table_ref [, table_ref ...]

join_clause:
    [INNER [LEFT | RIGHT] | OUTER [LEFT | RIGHT] | CROSS] JOIN table_ref

order_clause:
    ORDER BY col_name [ASC | DESC] [, col_name [ASC | DESC] ...]

table_ref:
    tbl_name [[AS] alias]
```
### SQL Server
```
SELECT
    [TOP count | TOP (count)]
    select_expr [, select_expr ...]
    [from_clause]
    [join_clause]
    [WHERE where_condition]
    [order_clause]

select_expr:
    expression [[AS] alias]

from_clause:
    FROM table_ref [, table_ref ...]

join_clause:
    [INNER [LEFT | RIGHT] | OUTER [LEFT | RIGHT] | CROSS] JOIN table_ref

order_clause:
    ORDER BY col_name [ASC | DESC] [, col_name [ASC | DESC] ...]

table_ref:
    tbl_name [[AS] alias]
```
