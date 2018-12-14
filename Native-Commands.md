Native commands control the operation of the Prisma/DB proxy, and is only executable by the administrative user defined in the environment variables / command line option / settings file.

## EXPORT SETTINGS
```
PRISMADB EXPORT SETTINGS TO file_uri
```
The database schema and encryption keys will be saved to the specified `file_uri`.
* `file_uri` is a string literal value. For more information, refer to [Language Structure - Literal Values](Language-Structure#literal-values)
#### Examples
```
PRISMADB EXPORT SETTINGS TO '/home/user/settings.json';
```

## UPDATE KEYS
> Coming soon
```
PRISMADB UPDATE KEYS
```
The database encryption keys will be regenerated and all columns in the database will be re-encrypted using the new keys.
#### Examples
```
PRISMADB UPDATE KEYS;
```

## ENCRYPT
```
PRISMADB ENCRYPT column [FOR (encryption_type,...)]
```
The specified column will be encrypted with the new encryption schemes, and any required supporting columns will be added.
* For more information on `column`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1) or [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `encryption_type`, refer to [Encryption Schemes](Encryption-Schemes)
* If the optional `[FOR (encryption_type,...)]` is omitted, the column will be encrypted with `STORE` by default.
#### Examples
```
PRISMADB ENCRYPT Product.Price;
PRISMADB ENCRYPT Product.Price FOR (SEARCH, ADDITION);
```

## DECRYPT
```
PRISMADB DECRYPT column
```
The specified column will be decrypted and any supporting columns will be removed.
* For more information on `column`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1) or [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
#### Examples
```
PRISMADB DECRYPT Product.Price;
```

## REGISTER USER (MySQL Only)
```
PRISMADB REGISTER USER userid PASS password
```
The specified user credentials will be stored in the proxy for authentication with both the client and server. This is required as credentials from MySQL clients are hashed.
* `userid` and `password` are string literal values. For more information, refer to [Language Structure - Literal Values](Language-Structure#literal-values)
#### Examples
```
PRISMADB REGISTER USER 'root' PASS 'qwerty123';
```