Overview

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
* connections
  * (common)
    * name
    * provider (sqlserver)
    * start (1)
    * end
    * enabled (true)
  * (database)
    * connection-string
    * database
    * server (localhost)
    * user
    * password
    * port
    * compatibility-level
    * batch-size (500)
  * (file and/or folder)
    * file
    * folder
    * error-mode
      * ThrowException
      * SaveAndContinue (default)
      * IgnoreAndContinue
    * delimiter
    * search-pattern
    * search-option
      * AllDirectories
      * TopDirectoryOnly (default)
    * line-delimiter
* templates
  * name
  * file
  * cache (false)
  * content-type
    * raw (default)
    * html