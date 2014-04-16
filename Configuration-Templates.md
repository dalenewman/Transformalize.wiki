## Outline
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
      * mail
        * from
        * to
        * cc
        * bcc
        * subject
        * host (an smtp server)
        * port (usually 25)
        * username
        * password
        * enable-ssl
        * html (default true, but beware of limited support in email viewers)
      * exec
        * file
        * arguments
    * mode(s) - allow you to limit actions to certain modes

## Overview
Templates allow you to mix text / html and variables to produce dynamic output.  Templates use the [C# Razor syntax](http://www.w3schools.com/aspnet/razor_syntax.asp).  The whole Transformalize `Process` along with Settings are accessible from within the template as @Model.Process and @Model.Settings._(your setting here)_.  If your process output is set to `internal`, you have access to it in the form or `Row`s.  The Row object is like a dictionary, in that you can access fields like row["_(your field here)_"].