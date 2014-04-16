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