Connections are external resource like databases and files.  They are used throughout the process.

####Common Attributes####

```xml
<add name="input" provider="sqlserver" enabled="true" />
```

+ **Name** things what you want, but I would recommend **input** and an **output** when that's all you have. The default name of an entities' connection is **input**, and an **output** is required.
+ **Provider** can be sqlserver (default), file, folder, internal, mysql, postgresql, elasticsearch, console, log, html, and mail.

####Database Attributes####

```xml
<add name="input"
     provider="sqlserver"
     connection-string=""
     batch-size="500"
 />
```
or
```xml
<add name="input"
     provider="sqlserver"
     server="localhost"
     database=""
     user=""
     password=""
     port=""
     batch-size="500"
/>
```

####File Attributes####

```xml
<add name="input"
     provider="file"
     file=""
     delimiter=","
     start="1"
/>
```

####Folder Attributes####

```xml
<add name=""
     provider="folder"
     delimiter=","
     start="1"
     error-mode="SaveAndContinue"
     search-pattern="*.*"
     search-option="TopDirectoryOnly" 
/>
```

+ **Error Modes** are `ThrowException`, `SaveAndContinue` (default), or `IgnoreAndContinue`.
+ **Search Option** are `AllDirectories`, or `TopDirectoryOnly` (default).

####Mail Properties####

```xml
<add name="mail"
     provider="mail"
     server=""
     port="25"
     user=""
     password=""
     enable-ssl="false"
/>
```
