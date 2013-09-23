Start with an XML configuration file.

<?xml version="1.0" encoding="utf-8" ?>
<process>
<providers>
<add name="sqlserver" type="System.Data.SqlClient.SqlConnection, System.Data, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089"/>
</providers>
<connections>
<add name="input" />
<add name="output" />
</connections>
</process>

