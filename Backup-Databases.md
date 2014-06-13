###Instructions###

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

###Running###

Notice that instead of a specific server name and folder, I have `@place-holders`.  If you host the xml configuration file on a web server, you may use url parameters like this:

`tfl.exe "http://localhost/full-backups.xml?Server=localhost%5cSQLEXPRESS&Folder=c%3a%5cctemp"`

Two import notes to consider when calling configuration from web server:

1. URL encode where necessary (e.g. I have URL encoded the `:` and `\` characters above).
2. Double quoted the command line argument to ensure it is read as a single argument.

