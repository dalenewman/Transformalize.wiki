## Setup SQL Server

To keep your development platform clean, run SQL Server in [Docker](https://www.docker.com).  Here is the command I used:

`docker run --name sqlserver -e ACCEPT_EULA=Y -e SA_PASSWORD=Secret1! -p 1433:1433 -d mcr.microsoft.com/mssql/server:2017-latest`

Once it's running, use a client of your choice create the Northwind database.  You can find the script [here](https://github.com/microsoft/sql-server-samples/tree/master/samples/databases/northwind-pubs) along with links for tools.

I used [HeidiSQL](https://www.heidisql.com) to run the script.  There was a problem though.  The script is full of the "GO" commands.  In order to run it, I used a regular expression to replace every *Go* with semicolon (e.g. `^[Gg][Oo]`).








