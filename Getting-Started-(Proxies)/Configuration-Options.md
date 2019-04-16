The Prisma/DB proxies can be started with the configuration either set in command-line, a JSON file or as environment variables.

If an configuration option is present in multiple locations, they will be loaded in the following order, with the next location overwriting the previous configuration set:

1. JSON file
1. Environment variables
1. Command-line

For the JSON settings file, it should be named as `settings.json` and placed in the root folder of the proxy application folder.

## MySQL
CLI Option | JSON/Env Variable | Description | Required | Default
--- | --- | --- | --- | ---
`-s` | `ServerAddress` | Network address of the MySQL server. | Yes |
`-t` | `ServerPort` | TCP port, on which the MySQL listens. | No | `3306`
`-d` | `Database` | Name of the database to use. | No |
`-u` | `UserId` | Username to authenticate the session with the database server. | No | `root`
`-p` | `Password` | Password that matches the username. | No |
`-l` | `ListenPort` | Local port, on which the proxy will listen. | No | `3306`
`-a` | `ListenAddress` | Local IP address, on which the proxy will listen. | No | `0.0.0.0`
`-ds` | `DatabaseSettings` | Path to the JSON file with Prisma/DB database settings. | No |
`-au` | `AdminUserId` | Username to authenticate the session with Prisma/DB administrative rights. | No | `root`

## SQL Server
CLI Option | JSON/Env Variable | Description | Required | Default
--- | --- | --- | --- | ---
`-s` | `DataSource` | Network address (with port / instance) of the SQL Server. | Yes |
`-d` | `InitialCatalog` | Name of the database to use. | Yes |
`-l` | `ListenPort` | Local port, on which the proxy will listen. | No | `1433`
`-a` | `ListenAddress` | Local IP address, on which the proxy will listen. | No | `0.0.0.0`
`-n` | `ServerName` | Name of proxy server to display to clients. | No | `Prisma/DB Proxy`
`-ds` | `DatabaseSettings` | Path to the JSON file with Prisma/DB database settings. | No |
`-au` | `AdminUserId` | Username to authenticate the session with Prisma/DB administrative rights. | No | `sa`

## PostgreSQL
CLI Option | JSON/Env Variable | Description | Required | Default
--- | --- | --- | --- | ---
`-s` | `ServerAddress` | Network address of the PostgreSQL server. | Yes |
`-t` | `ServerPort` | TCP port, on which the PostgreSQL listens. | No | `5432`
`-d` | `Database` | Name of the database to use. | No |
`-l` | `ListenPort` | Local port, on which the proxy will listen. | No | `5432`
`-a` | `ListenAddress` | Local IP address, on which the proxy will listen. | No | `0.0.0.0`
`-ds` | `DatabaseSettings` | Path to the JSON file with Prisma/DB database settings. | No |
`-au` | `AdminUserId` | Username to authenticate the session with Prisma/DB administrative rights. | No | `postgres`
`-cc` | `CockroachMode` | Enables CockroachDB compatibility mode for connecting to a CockroachDB server. | No | `false`