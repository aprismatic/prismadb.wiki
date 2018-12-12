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
Table | `tbl_name` or<br />`` `tbl_name` ``
Column | `col_name` or<br />`` `col_name` `` or<br />`tbl_name.col_name` or<br />`` `tbl_name`.`col_name` ``

### SQL Server
Schema Object | Representation
--- | ---
Table | `tbl_name` or<br />`[tbl_name]`
Column | `col_name` or<br />`[col_name]` or<br />`tbl_name.col_name` or<br />`[tbl_name].[col_name]`

## Expression Syntax
```
expr:
    column
  | literal_value
  | expr + expr
  | expr - expr
  | expr * expr
  | expr / expr
  | expr = expr
  | expr != expr
  | expr > expr
  | expr < expr
  | expr >= expr
  | expr <= expr
  | expr !> expr
  | expr !< expr
  | column [NOT] IN (literal_value,...)
  | column IS [NOT] NULL
  | expr AND expr
  | expr OR expr
  | (expr)
```