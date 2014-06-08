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
  * (mail)
    * server (aka host, an smtp server)
    * port (usually 25)
    * user
    * password
    * enable-ssl