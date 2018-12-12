## Literal Values
### MySQL
Literal Data Type | Representation
--- | ---
String | `'a string'` or<br />`"a string"`
Numeric | `123`, `1.23`
Date & Time | `'YYYY-MM-DD HH:MM:SS'` or<br />`'YY-MM-DD HH:MM:SS'`

### SQL Server
Literal Data Type | Representation
--- | ---
String | `'a string'`
Numeric | `123`, `1.23`
Date & Time | `'YYYY-MM-DD HH:MM:SS'` or<br />`'YY-MM-DD HH:MM:SS'`

## Schema Object Names
### MySQL
Schema Object | Representation
--- | ---
Table | `table_name` or<br />`` `table_name` ``
Column | `column_name` or<br />`` `column_name` `` or<br />`table_name.column_name` or<br />`` `table_name`.`column_name` ``

### SQL Server
Schema Object | Representation
--- | ---
Table | `table_name` or<br />`[table_name]`
Column | `column_name` or<br />`[column_name]` or<br />`table_name.column_name` or<br />`[table_name].[column_name]`

## Expression Syntax
```
expression:
    column
  | literal_value
  | expression + expression
  | expression - expression
  | expression * expression
  | expression / expression
  | expression = expression
  | expression != expression
  | expression > expression
  | expression < expression
  | expression >= expression
  | expression <= expression
  | expression !> expression
  | expression !< expression
  | column [NOT] IN (literal_value[, literal_value ...])
  | column IS [NOT] NULL
  | expression AND expression
  | expression OR expression
  | (expression)
```