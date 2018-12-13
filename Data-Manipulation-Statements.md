## SELECT
### MySQL
```
SELECT
    * | select_expression,...
    FROM table_reference,...
    [join_clause...]
    [WHERE where_condition]
    [GROUP BY column,...]
    [LIMIT count]
    [ORDER BY order_column,...]

select_expression:
    expression [[AS] alias]
  | table.*

join_clause:
    [INNER | LEFT [OUTER] | RIGHT [OUTER] | FULL [OUTER] | CROSS] JOIN
    table_reference [ON column = column]

where_condition:
    expression

order_column:
    column [ASC | DESC]

table_reference:
    table [[AS] alias]
```
* For more information on `expression`, refer to [Language Structure - Expression Syntax](Language-Structure#expression-syntax)
* For more information on `table`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* `alias` follows the same syntax as `table` or `column`.
* `count` is an integer literal value. For more information, refer to [Language Structure - Literal Values](Language-Structure#literal-values)

### SQL Server
```
SELECT
    [TOP count | TOP (count)]
    * | select_expression,...
    FROM table_reference,...
    [join_clause...]
    [WHERE where_condition]
    [GROUP BY column,...]
    [ORDER BY order_column,...]

select_expression:
    expression [[AS] alias]
  | table.*

join_clause:
    [INNER | LEFT [OUTER] | RIGHT [OUTER] | FULL [OUTER] | CROSS] JOIN
    table_reference [ON column = column]

where_condition:
    expression

order_column:
    column [ASC | DESC]

table_reference:
    table [[AS] alias]
```
* For more information on `expression`, refer to [Language Structure - Expression Syntax](Language-Structure#expression-syntax)
* For more information on `table`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* `alias` follows the same syntax as `table` or `column`.
* `count` is an integer literal value. For more information, refer to [Language Structure - Literal Values](Language-Structure#literal-values)