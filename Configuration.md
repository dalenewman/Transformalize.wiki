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
  * settings (accessible within template, like @Model.settings.name)
    * name
    * value
    * type
  * actions
    * action
      * copy (the output of the template to...)
        * file
      * open (aka "start" using the application designated to handle the extension)
        * file
      * run (the output of the template...)
        * connection
      * web (a web-request)
        * url
        * method (get)
    * mode(s) - allow you to limit actions to certain modes