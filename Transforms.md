Transforms usually corresponds to a .NET framework method.  The method attribute is required.  When the method needs parameters, set a single parameter with the parameter _attribute_ (e.g. `parameter="field"`), set all parameters with an asterisk (e.g. `parameter="*"`), and set specific parameters with the parameters element (e.g. `<parameters><add field="p1"/><add field="p2"/></parameters>`).

### Concat
`{"name":"Concat", "description":"Concatenates input parameters to single output"}`

    <add method="concat">
      <parameters>
        <add field="name"/>
        <add name="space" value=" "/>
        <add field="description"/>
      </parameters>
    </add>

`{"output":"Concat Concatenates input parameters to single output"}`

### Convert
`{"name":"Convert", "desc":"Converts input to a specified datatype.", "input":"10"}`

    <add method="convert" to="int32" />

`{"output":10}`

### Expression
`{"name":"Expression", "desc":"Runs expressions using NCalc library", "x":2, "y":5}`

    <add method="expression" expression="x+y">
      <parameters>
        <add field="x"/>
        <add field="y"/>
      </parameters>
    </add>

`{"output":8}`

See [NCalc](https://ncalc.codeplex.com/) for expression syntax.

### Distance

`{"name":"Distance",
  "desc":"Calculates distance between two coordinates.",
  "lat":42.101025,
  "long":-86.48423}`

    <add method="distance"
         units="miles"
         from-lat="lat"
         from-long="long"
         to-lat="28.419385"
         to-long="-81.581234">
    </add>

`{"output":985.32863773508757}`

### Format

`{"name":"Format", "desc":"Compose a string with smart place-holders.", "first":"John", "last":"Doe"}`

    <add method="format" format="The full name is {0} {1}.">
      <parameters>
        <add field="first"/>
        <add field="last"/>
      </parameters>
    </add>

`{"output":"The full name is John Doe."}`

See [Composite Formatting](http://msdn.microsoft.com/en-us/library/txafckwd.aspx) for format syntax.

### From JSON ([What is JSON?](http://www.w3schools.com/json/))
    <add method="fromjson">
      <fields>
        <add name="" type="" .../>
        <add name="" type="" .../>
        ...
      </fields>
    </add>
### From Regex ([Regular Expressions - Named Groups](http://www.regular-expressions.info/named.html))
    <add method="fromregex" pattern=""><!-- where pattern contains named groups that match fields -->
      <fields>
        <add name="" type="" .../>
        <add name="" type="" .../>
        ...
      </fields>
    </add>
### From XML ([What is XML?](http://www.w3schools.com/xml/))
    <add method="fromxml" >
      <fields>
        <add name="x" type="" .../><!-- where x or @x matches element name or attribute name -->
        <add name="" type="" .../>
        ...
      </fields>
    </add>
### Get Hash Code ([Object.GetHashCode](http://msdn.microsoft.com/en-us/library/system.object.gethashcode.aspx))
    <!-- produces a mostly unique int32 value for a given object -->
    <add method="gethashcode" />
### Insert ([StringBuilder.Insert](http://msdn.microsoft.com/en-us/library/system.text.stringbuilder.aspx))
    <add method="insert" index="" value="" />
### Javascript ([Javascript.NET](https://javascriptdotnet.codeplex.com/))
    <!-- runs javascript with Javascript.NET library -->
    <add method="javascript" script="" parameter="">
      <scripts>
        <add name="n"/><!-- where n is defined in process <scripts/> element. -->
      </scripts>
      <parameters/>
    </add>
### Join ([String.Join](http://msdn.microsoft.com/en-us/library/System.String.Join.aspx))
    <!-- similar to concat method, except puts a separator in between each input -->
    <add method="join" separator="s" parameter=""><!-- where s is any text you want in between each parameter -->
      <parameters/>
    </add>
### Left
    <add method="left" length="" />
### Map
    <add method="map" map="" />
### Pad Left
    <add method="padleft" total-width="" padding-char="" />
### Pad Right
    <add method="padright" total-width padding-char />
### Right
    <add method="right" length="" />
### Regex Replace
    <add method="regexreplace" pattern="" replacement="" count="" />
### Remove
    <add method="remove" start-index="" length="" />
### Replace
    <add method="replace" old-value="" new-value="" />
### Substring
    <add method="substring" start-index="" length="" />
### Template
    <add method="template" template="" parameter="">
      <templates/>
      <parameters/>
    </add>
### To JSON
    <add method="tojson" parameter="">
      <parameters/>
    </add>
### To Local Time
    <add method="tolocaltime" />
### To Lower
    <add method="tolower" />
### ToString
    <add method="tostring" format="" />
### To Upper
    <add method="toupper" />
### Trim
    <add method="trim" trim-chars="" />
### Trim End
    <add method="trimend" trim-chars="" />
### Trim Start
    <add method="trimstart" trim-chars="" />