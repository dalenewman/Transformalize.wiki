###Instructions###

```xml
<?xml version="1.0" encoding="utf-8"?>
<transformalize>
	<processes>
		<add name="FullBackup" enabled="true">
		  <connections>
			<add name="input" server="@Server" database="master" />
			<add name="output" provider="file" file="c:\temp\backup.sql" include-header="false" />
		  </connections>
		  <actions>
			<add action="run" file="c:\temp\backup.sql" connection="input" />
		  </actions>
		  <entities>
			<add name="DatabaseBackups" detect-changes="false">
			  <sql-override sql="
				SELECT [name] AS [Database]
				FROM sys.databases WITH (NOLOCK)
				WHERE [state] = 0
				AND database_id &gt; 4;                    
			  "
			  />
			  <fields>
				<add name="Database" length="128" output="false" />
			  </fields>
			  <calculated-fields>
				<add name="Now" type="datetime" output="false">
				  <transforms>
					<add method="now" to-time-zone="Eastern Standard Time" />
				  </transforms>
				</add>
				<add name="Sql" length="2000" primary-key="true">
				  <transforms>
					<add method="format" format="BACKUP DATABASE [{0}] TO DISK = N'@Folder\{0}-{1:yyyyMMdd-HHmmss}.bak' WITH NOFORMAT, NOINIT, NAME = '{0} Full Backup', SKIP, NOREWIND, NOUNLOAD, STATS = 10;">
					  <parameters>
						<add field="Database" />
						<add field="Now" />
					  </parameters>
					</add>
				  </transforms>
				</add>
			  </calculated-fields>
			</add>
		  </entities>
		</add>
	</processes>
</transformalize>
```

###Running###

Instead of a hard-coding a specific server name and folder, I used place-holders for `@Server` and `@Folder`.  When I run it, I will pass in the specific server and folder via URL parameters.

`tfl.exe "http://localhost/full-backups.xml?Server=localhost%5cSQLEXPRESS&Folder=c%3a%5cctemp"`

Three important notes to consider when calling a configuration like this:

1. Your configuration file must be hosted on a web server.  A web server understands that anything after the `?` character is a query string.
2. URL encode where necessary (e.g. I have URL encoded the `:` and `\` characters above).
3. Double quoted the command line argument to ensure it is read as a single argument.

###Explanation###

####Connections####
An input and output connection is defined.  In this case, the input is SQL Server because the default provider is `sqlserver`.  The output is `c:\temp\backup.sql`.

```xml
<add name="input" server="@Server" database="master" />
<add name="output" provider="file" file="c:\temp\backup.sql" include-header="false" />
```

####Entities####

Normally, you don't provide the SQL for an entity, but you can over-ride the SQL run with the `sql-override` element if you want to.  This query will pull all the user database names:

```sql
SELECT [name] AS [Database]
FROM sys.databases WITH (NOLOCK)
WHERE [state] = 0
AND database_id > 4;
```

####Fields####

I define the expected database field and then two calculated-fields.  The first field, with a `now` transform generates the current date time.  The second composes a SQL statement to backup the database:

```xml
        <add name="Sql" length="1000" primary-key="true">
          <transforms>
            <add method="format" format="BACKUP DATABASE [{0}] TO DISK = N'@Folder\{0}.{1:yyyy.MM.dd}.bak' WITH NOFORMAT, NOINIT, NAME = '{0} Full Backup', SKIP, NOREWIND, NOUNLOAD, STATS = 10;">
              <parameters>
                <add field="Database" />
                <add field="Now" />
              </parameters>
            </add>
          </transforms>
        </add>
```

The transform uses the `format` method, which is implemented with the .NET `string.Format()` method.  I have included the Database and Now fields as parameters and set place-holders {0} and {1} for them in the intended SQL.  When the data is output to the file, it comes out like this:

```bash
BACKUP DATABASE [Northwind] TO DISK = N'c:\temp\SqlBackups\Northwind-20140613-160308.bak' WITH NOFORMAT, NOINIT, NAME = 'Northwind Full Backup', SKIP, NOREWIND, NOUNLOAD, STATS = 10;
BACKUP DATABASE [pubs] TO DISK = N'c:\temp\SqlBackups\pubs-20140613-160308.bak' WITH NOFORMAT, NOINIT, NAME = 'pubs Full Backup', SKIP, NOREWIND, NOUNLOAD, STATS = 10;
BACKUP DATABASE [AdventureWorks] TO DISK = N'c:\temp\SqlBackups\AdventureWorks-20140613-160308.bak' WITH NOFORMAT, NOINIT, NAME = 'AdventureWorks Full Backup', SKIP, NOREWIND, NOUNLOAD, STATS = 10;
...
```

####Actions####
By default, an action runs after the process.  Here is the definition for the action that runs the newly created SQL script:

```xml
<add action="run" file="c:\temp\backup.sql" connection="input" />
```

This basically says "Run the contents of `c:\temp\backup.sql` against the input connection.

If everything goes as expected, TFL will output something like this:

```bash
16:03:08 | Info | FullBackup | DatabaseBackups..... | Completed 39 rows in NowOperation: 0 seconds.
16:03:08 | Info | FullBackup | DatabaseBackups..... | Completed 39 rows in TimeZoneOperation (Now): 0 seconds.
16:03:08 | Info | FullBackup | DatabaseBackups..... | Completed 39 rows in FormatOperation (Sql): 0 seconds.
16:03:08 | Info | FullBackup | DatabaseBackups..... | Completed 39 rows in TruncateOperation: 0 seconds.
16:03:09 | Info | FullBackup | DatabaseBackups..... | Processed 39 inserts, and 0 updates in DatabaseBackups.
16:14:55 | Info | FullBackup | All................. | backup.sql ran successfully.
16:14:55 | Info | FullBackup | All................. | Process affected 39 records in 00:11:46.2697843.
```