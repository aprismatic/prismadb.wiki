## 1. Install Docker
Install Docker by following the instructions at https://docs.docker.com/install/.

> Windows only: After the installation is finished, make sure that Docker is switched to Linux containers. It could be done by right-clicking the Docker icon in the taskbar and choosing the respective menu item.


## 2. Pull the Latest Database Server Image That Supports Prisma/DB
Pull the Linux SQL Server with full-text search installed:
```PowerShell
docker pull aprismatic/mssql-server-linux-fulltext:latest
```
For a full list of supporting database server images, refer to [Supporting Images](Docker-Images#supporting-images)


## 3. Pull / Load the Latest Prisma/DB Proxy Image
### IF you are provided with docker image in a tarball (`.tar`)
Load the tarball into Docker:
```PowerShell
docker load -i /path/to/image-tarball.tar
```

And check the image name:
```PowerShell
docker image ls
```

### OR, if you are provided with docker registry credentials
Login to the registry with the provided credentials, and pull the latest Linux Alpine build with query & response console output:
```PowerShell
docker login aprismatic.azurecr.io -u <username> -p <password>

docker pull aprismatic.azurecr.io/prismadb-proxy-mssql:debug-alpine
```
For a full list of Prisma/DB proxy images, refer to [Docker Images](Docker-Images)


## 4. Launch the Database Server Container
And set the password for `sa` to `saPwd123`:
```PowerShell
docker run -d --rm --name prismadb-db -p 1433:1433 -e SA_PASSWORD=saPwd123 -e ACCEPT_EULA=Y aprismatic/mssql-server-linux-fulltext
```

## 5. Launch the Prisma/DB Proxy Container
And link it to the database container:
```PowerShell
docker run --rm --name prismadb-proxy -p 4000:4000 --link=prismadb-db -e ListenPort=4000 -e DataSource=prismadb-db,1433 -e InitialCatalog=testdb aprismatic.azurecr.io/prismadb-proxy-mssql:debug-alpine
```
This command sets the environment variables of the docker container for use with the proxy. For a full list of environment variables, refer to [Configuration Options](Configuration-Options)


## 6. Obtain SQL Client to Connect to the Database Through the Prisma/DB Proxy
We recommend `sqlcmd` for SQL Server, available at `https://docs.microsoft.com/en-us/sql/tools/sqlcmd-utility`. For a full list of supported clients, refer to [Supported Clients](Supported-Clients)


## 7. Try out the Encrypted Database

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

Connect to the database server directly (`localhost,1433`) using any database management tool (HeidiSQL, MySQL Workbench, etc.) and you would be able to see the partially encrypted database as it is stored on the server, with the data in selected columns being encrypted.

For more sample Docker scripts: [Sample Docker Scripts](Sample-Docker-Scripts)
