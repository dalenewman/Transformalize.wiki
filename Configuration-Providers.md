Providers are used by connections.  This configuration element allows you to change the technical .NET "type" of providers.  Most of the time, you won't need a providers section.  All the supported providers are included automatically.

Currently, only the "sqlserver" provider is implemented for both input and output.  The rest of the providers are only partially implemented.  They will be implemented as needs dictate, or other developers step up to implement them. 

* providers
  * name
  * type
    * (input)
      * sqlserver (default)
      * file
      * folder
      * internal
      * mysql
    * (output)
      * sqlserver
      * file (limited to single entity) 
