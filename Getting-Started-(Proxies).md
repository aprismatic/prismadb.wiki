## Quick Start

### 1. Install Docker
Install Docker by following the instructions at https://docs.docker.com/install/.

> Windows only: After the installation is finished, make sure that Docker is switched to Linux containers. It could be done by right-clicking the Docker icon in the taskbar and choosing the respective menu item.


### 2. Pull the latest database server image that supports Prisma/DB
Pull the Linux SQL Server with full-text search installed:
```PowerShell
docker pull aprismatic/mssql-server-linux-fulltext:latest
```
For a full list of supporting database server images, refer to [Supporting Images](Getting-Started-(Proxies)#supporting-images)


### 3. Pull / load the latest Prisma/DB proxy image
#### IF you are provided with docker image in a tarball (`.tar`)
Load the tarball into Docker:
```PowerShell
docker load -i /path/to/image-tarball.tar
```
#### OR, if you are provided with docker registry credentials
Login to the registry with the provided credentials, and pull the latest Linux Alpine build with query & response console output:
```PowerShell
docker login aprismatic.azurecr.io -u <username> -p <password>
docker pull aprismatic.azurecr.io/prismadb-proxy-mssql:alpine-debug
```
For a full list of Prisma/DB proxy images, refer to [Docker Images](Getting-Started-(Proxies)#docker-images)


### 4. Launch the database server container
And set the password for `sa` to `saPwd123`:
```PowerShell
docker run -d --rm --name prismadb-db -p 1433:1433 -e SA_PASSWORD=saPwd123 -e ACCEPT_EULA=Y aprismatic/mssql-server-linux-fulltext
```

### 5. Launch the Prisma/DB proxy container
And link it to the database container:
```PowerShell
docker run --rm --name prismadb-proxy -p 4000:4000 --link=prismadb-db -e ListenPort=4000 -e DataSource=prismadb-db,1433 -e InitialCatalog=testdb aprismatic.azurecr.io/prismadb-proxy-mssql:alpine-debug
```
This command sets the environment variables of the docker container for use with the proxy. For a full list of environment variables, refer to [Configuration Options](Getting-Started-(Proxies)#configuration-options)


### 6. Obtain SQL client to connect to the database through the Prisma/DB Proxy
We recommend `sqlcmd` for SQL Server, available at `https://docs.microsoft.com/en-us/sql/tools/sqlcmd-utility`. For a full list of supported clients, refer to [Supported Clients](Getting-Started-(Proxies)#supported-clients)


### 7. Try out the encrypted database

Login to the proxy using the following parameters:

```
Server:   localhost
Port:     4000
Username: sa
Password: saPwd123
```

Now you can use some of the following queries to try out the encrypted database:

```SQL
CREATE TABLE t1
(
	a INT ENCRYPTED FOR (MULTIPLICATION, ADDITION, SEARCH),
	b INT ENCRYPTED FOR (MULTIPLICATION, ADDITION, SEARCH),
	c INT,
	d VARCHAR(30) ENCRYPTED FOR (STORE, SEARCH),
	e VARCHAR(30)
);

INSERT INTO t1 (a, b, c, d, e) VALUES
( 1,  2,   3, 'Hello', 'Prisma/DB'),
(12,  0,   7, 'Test', 'data'),
( 0,  2, 123, 'This is encrypted', 'And this is not'),
(71, 67,  13, 'Last', 'row');

-- Arithmetic operations and search over encrypted values
SELECT a, b, a + b AS SUM, b * a AS MUL, (b * a) + b AS EXPR
FROM   t1
WHERE  b = 2;
```

Please note that Prisma/DB currently supports only a subset of the full SQL.
We are constantly working to support more.
If you encounter a problem with your queries, please head to the Issues section and let us know!

Connect to the database server directly (it's at `localhost:3306`) using any database management tool (HeidiSQL, MySQL Workbench, etc.) and you would be able to see the partially encrypted database as it is stored on the server, with the data in selected columns being encrypted.


## Configuration Options
The Prisma/DB proxies can be started with the configuration either set in command-line, a JSON file or as environment variables.

If an configuration option is present in multiple locations, they will be loaded in the following order, with the next location overwriting the previous configuration set:

1. JSON file
1. Environment variables
1. Command-line

For the JSON settings file, it should be named as `settings.json` and placed in the root folder of the proxy application folder.

### MySQL
CLI Option | CLI Alt | JSON/Env Variable | Description | Required | Default
--- | --- | --- | --- | --- | ---
`--ServerAddress` | `-s` | `ServerAddress` | Network address of the MySQL. | Yes |
`--ServerPort` | `-t` | `ServerPort` | TCP port, on which the MySQL listens. | No | `3306`
`--Database` | `-d` | `Database` | Name of the database to use. | No |
`--UserId` | `-u` | `UserId` | Username to authenticate the session with the database server. | No | `root`
`--Password` | `-p` | `Password` | Password that matches the username. | No |
`--ListenPort` | `-l` | `ListenPort` | Local port, on which the proxy will listen. | No | `3306`
`--ListenAddress` | `-a` | `ListenAddress` | Local IP address, on which the proxy will listen. | No | `0.0.0.0`
`--DatabaseSettings` | `-ds` | `DatabaseSettings` | Path to the JSON file with Prisma/DB database settings. | No |
`--AdminUserId` | `-au` | `AdminUserId` | Username to authenticate the session with Prisma/DB administrative rights. | No | `root`
`--Help` | `-?` | | Displays help text. | |
#### CLI Examples
```PowerShell
dotnet PrismaDB-Proxy-MySQL.dll -l 4000 -s example.com -t 3306 -d MyTestDB
```


### SQL Server
CLI Option | CLI Alt | JSON/Env Variable | Description | Required | Default
--- | --- | --- | --- | --- | ---
`--DataSource` | `-s` | `DataSource` | Network address (with port / instance) of the SQL Server. | Yes |
`--InitialCatalog` | `-d` | `InitialCatalog` | Name of the database to use. | Yes |
`--UserId` | `-u` | `UserId` | Username to authenticate the session with the database server. | No | `sa`
`--Password` | `-p` | `Password` | Password that matches the username. | No |
`--ListenPort` | `-l` | `ListenPort` | Local port, on which the proxy will listen. | No | `1433`
`--ListenAddress` | `-a` | `ListenAddress` | Local IP address, on which the proxy will listen. | No | `0.0.0.0`
`--ServerName` | `-n` | `ServerName` | Name of proxy server to display to clients. | No | `Prisma/DB Proxy`
`--DatabaseSettings` | `-ds` | `DatabaseSettings` | Path to the JSON file with Prisma/DB database settings. | No |
`--AdminUserId` | `-au` | `AdminUserId` | Username to authenticate the session with Prisma/DB administrative rights. | No | `sa`
`--Help` | `-?` | | Displays help text. | |
#### CLI Examples
```PowerShell
dotnet PrismaDB-Proxy-MSSQL.dll -l 4000 -s 127.0.0.1\MSSQLInstance -d MyTestDB
```
```PowerShell
dotnet PrismaDB-Proxy-MSSQL.dll -l 4000 -s example.com,1433 -d MyTestDB
```

## Supported Clients
### MySQL
Client |  URL | Supported
--- | --- | ---
MySQL CLI | | Yes
MySQL Shell | https://dev.mysql.com/downloads/shell/ | Yes
HeidiSQL | https://www.heidisql.com/ | Yes
.NET MySqlConnector | https://www.nuget.org/packages/MySqlConnector/ | Partial*
.NET MySql.Data | https://www.nuget.org/packages/MySql.Data/ | Partial*
MySQL Workbench | https://dev.mysql.com/downloads/workbench/ | No

### SQL Server
Client |  URL | Supported
--- | --- | ---
sqlcmd | https://docs.microsoft.com/en-us/sql/tools/sqlcmd-utility | Yes
.NET System.Data.SqlClient | https://www.nuget.org/packages/System.Data.SqlClient/ | Partial*
SQL Server Management Studio | https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms | No
HeidiSQL | https://www.heidisql.com/ | No

> \* Prepared statements are not supported. Therefore, for some clients (especially .NET clients), you may need to set `SqlCommand.CommandType` to `CommandType.Text`.


## Docker Images
### MySQL
Image: `aprismatic.azurecr.io/prismadb-proxy-mysql`

Tag | Description
--- | ---
`alpine` | Linux Alpine build
`alpine-debug` | Linux Alpine build with query & response console output
`win-sac2016` | Windows Server 2016 build
`win-sac2016-debug` | Windows Server 2016 build with query & response console output
`latest` |  Same as `alpine`
`debug` | Same as `alpine-debug`

### SQL Server
Image: `aprismatic.azurecr.io/prismadb-proxy-mssql`

Tag | Description
--- | ---
`alpine` | Linux Alpine build
`alpine-debug` | Linux Alpine build with query & response console output
`win-sac2016` | Windows Server 2016 build
`win-sac2016-debug` | Windows Server 2016 build with query & response console output
`latest` |  Same as `alpine`
`debug` | Same as `alpine-debug`

### Supporting Images
#### MySQL Server Image
Image: `bazzilic/prismadb-mysql`

Tag | Description
--- | ---
`latest` | Linux MySQL Server with UDFs necessary for homomorphic operations

#### SQL Server Images
Image: `aprismatic/mssql-server-linux-fulltext`

Tag | Description
--- | ---
`latest` | Linux SQL Server with full-text search installed necessary for `WILDCARD` encryption

Image: `aprismatic/mssql-server-windows-developer-fulltext`

Tag | Description
--- | ---
`latest` | Windows SQL Server with full-text search installed necessary for `WILDCARD` encryption
