Overview

* providers
  * name
  * type
* connections
  * (common)
    * name
    * provider
    * start
    * end
    * enabled
  * (database)
    * connection-string
    * database
    * server
    * user
    * password
    * port
    * compatibility-level
    * batch-size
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
      * 
    * line-delimiter