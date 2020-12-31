## Setup SQL Server

`docker run --name sqlserver -e ACCEPT_EULA=Y -e SA_PASSWORD=Secret1! -p 1433:1433 -d mcr.microsoft.com/mssql/server:2017-latest`

Once it's up and running, use the SQL tool of your choice create the Northwind database.  You can find the SQL script [here](https://github.com/microsoft/sql-server-samples/tree/master/samples/databases/northwind-pubs) along with links for tools.  I use HeidiSQL.







