## Setup SQL Server

To keep your development platform clean, run [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-2017) in [Docker](https://www.docker.com).  Here is the command I used:

`docker run --name sqlserver -e ACCEPT_EULA=Y -e SA_PASSWORD=Secret1! -p 1433:1433 -d mcr.microsoft.com/mssql/server:2017-latest`

Once it's running, use a client of your choice to create the Northwind database.  You can find the script and links to clients [here](https://github.com/microsoft/sql-server-samples/tree/master/samples/databases/northwind-pubs).

There's a potential problem with the script.  It is full of "GO" commands.  This is fine if you're using SQL Server specific clients, but incompatible with my [HeidiSQL](https://www.heidisql.com) client.  So, I used a regular expression to replace every `GO` with a semicolon (e.g. `^[Gg][Oo]`).

If all goes well, the script will create and populate a database named Northwind.  If it did, you are ready to follow along on the Transformalize [ReadMe](https://github.com/dalenewman/Transformalize/blob/master/README.md).  








