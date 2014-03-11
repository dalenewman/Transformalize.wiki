+ concat - concatenates (joins) text end to end
 + parameters
+ convert - converts to another data type
 + to = datatype
 + format = input format (optional)
+ distance - calculates distance between geo coordinates
 + units = meters, kilometers, or miles
 + from-lat = input field or literal latitude
 + from-long = input field or literal longitude
 + to-lat = input field or literal latitude
 + to-long = input field or literal longitude
+ distinctwords - removes duplicate words from a sentence
 + separator = character that separates the words
+ expression - performs mathematical expressions
 + expression - see [NCalc](https://ncalc.codeplex.com/)
 + parameter(s)
+ format - performs composite formatting with place-holders and format codes
 + format - see [Composite Formatting](http://msdn.microsoft.com/en-us/library/txafckwd.aspx)
 + parameter(s)
+ fromjson - parses json into separate output
 + field(s)
+ fromregex - parses text into separate output using regular expression groups
 + pattern
 + field(s)
+ fromxml - parses xml into separate output using element or attribute names
  + field(s)
+ filter - filters to rows matching value given an operator
  + value
  + operator
    + Equal
    + NotEqual
    + GreaterThan
    + GreaterThanEqual
    + LessThan
    + LessThanEqual
+ gethashcode - produces the same integer given the same string 
+ if - performs simple if-then-else logic
  + left (parameter)
  + operator
    + Equal
    + NotEqual
    + GreaterThan
    + GreaterThanEqual
    + LessThan
    + LessThanEqual
  + right (parameter)
  + then (parameter)
  + else (parameter)
+ insert - inserts text into specific string of other text
 + start-index
 + value
+ javascript - runs javascript
 + script(s)
 + parameter(s)
+ join - joins text with separator in between
 + separator
 + parameters
+ left - keeps specific length of left-most characters from text, discards the rest
 + length
+ length - measures length (number of characters) of text
+ map - maps specific input to specific output, based on static values or sql query
 + map (reference)
+ padleft - pads character to left of string to given length
 + total-width
 + padding-char
+ padright - pads character to right of string to given length
 + total-width
 + padding-char
+ regexreplace - replaces characters matched by regular expression with replacement text
 + pattern
 + replacement
 + count
+ remove - removes characters at a specific starting point and length from a string
 + start-index
 + length
+ replace - replaces exact characters match with replacement text
 + old-value
 + new-value
+ right - keeps specific length of right-most characters from text, discards the rest
 + length
+ substring - keeps specific length of text at a starting index, discards the rest
 + start-index
 + length
+ template - runs razor template engine
 + template(s)
 + template-model-type
 + parameter(s)
+ timeofday - converts time portion of datetime to total days, hours, minutes, seconds, or milliseconds
 + time-component
 + parameter
+ tojson - combines multiple inputs into json
 + parameters(s)
+ timezone - converts time between time zones
 + from-time-zone
 + to-time-zone (optionally inherit setting from project's time-zone)
+ tolower - converts text to lower case
+ tostring - converts non strings to strings respecting format codes
 + format
+ totitlecase - converts text to title case (or proper case)
+ toupper - converts text to upper case
+ trim - trims specific characters from start and end of text
 + trim-chars
+ trimend - trims specific characters from end of text
 + trim-chars
+ trimstart - trims specific characters from start of text
 + trim-chars
+ trimstartappend - append separator and result of trimstart to original string
 + trim-chars
 + separator

### Concat
Concat combines two or more fields or parameters.  Use the parameters collection to specify the fields and/or value parameters to control the order of concatenation.

Input: `{"input1":"Hello", "input2":"World"}`

    <add method="concat">
      <parameters>
        <add field="name"/>
        <add name="space" value=" "/>
        <add field="description"/>
      </parameters>
    </add>

Output: `{"output":"Hello World"}`

### Convert

Data comes in different types, e.g. dates, numbers, etc.  Sometimes you need to change the type.  If you know your data is convertible, use Convert to convert to a specified data type.  Data types include:

- string
- int16
- int32 or int
- int64 or long
- datetime
- double
- decimal
- char
- boolean or bool
- single
- guid

Input: `{"input":"10"}`

    <add method="convert" to="int32" />

Output: `{"output":10}`

Note the output 10 is not surrounded by double-quotes anymore.  10 is an integer now.

### Expression

The expression transform is for quick, mostly mathematical expressions.  Use the parameters collection to pass in fields or values.  To find out what kind of expressions you can perform, refer to the [NCalc](https://ncalc.codeplex.com/) project page.

Input: `{"x":2, "y":5}`

    <add method="expression" expression="x+y*10">
      <parameters>
        <add field="x"/>
        <add field="y"/>
      </parameters>
    </add>

Output: `{"output":80}`

### Distance

The Distance transform calculates meters, kilometers, or miles between two coordinates.  The transform's attributes `from-lat`, `from-long`, `to-lat`, and `to-long` refer to fields, or coordinates in decimal format.  In the example below, the from coordinates are input fields, and the to coordinates are decimal  coordinates.  While the `from` coordinates change with input, the `to` coordinates stay the same.  The transform calculates distance for each input record.

Input: `{"lat":42.101025,"long":-86.48423}`

    <add method="distance"
         units="miles"
         from-lat="lat"
         from-long="long"
         to-lat="28.419385"
         to-long="-81.581234">
    </add>

Output: `{"output":985.32863773508757}`

### Format

The Format transform allows you to compose strings with place-holders, and add formatting as well.  To find out what you can do with it, see [Composite Formatting](http://msdn.microsoft.com/en-us/library/txafckwd.aspx).  Here is an example using place holders, and applying a currency format to a number.

Input: `{"name":"candy", "price":7}`

    <add method="format" format="{0} is sold for {1:c}.">
      <parameters>
        <add field="name"/>
        <add field="price"/>
      </parameters>
    </add>

Output: `{"output":"Candy is sold for $7.00."}`

### From JSON

JSON, or JavaScript Object Notation, is a text-based open standard designed for human-readable data interchange.  JSON is easily evaluated and turned into `objects` by JavaScript interpreters (like the one in your favorite web-browser).  This transform expects to receive a valid row of JSON and produce one or more separate fields.  You must provide a field mapping (or collection) and specify the name and type for each field.  If you don't know the type, the default `string` is used.

If `input` is: `{"name":"tennis balls","color":"green","qty":3}`

Input: `{"data":input}`

    <add method="FromJson">
      <fields>
        <add name="name"/>
        <add name="color"/>
        <add name="qty" type="int" />
      </fields>
    </add>

The output would look the same as the input because I'm showing it to you using the JSON format.  But, the idea is to have a single string of JSON input, and produce multiple separate fields of output.

### From Regex

Regex is short for "regular expression."  In computing, a regular expression is a sequence of characters that forms a search pattern, mainly for use in pattern matching with strings, or string matching.  Use the From Regex transform when you have one, somewhat complicated input, and you want to produce multiple outputs.  From Regex the .NET Framework implementation of [named groups](http://www.regular-expressions.info/named.html).  Here is an example:

Input: `{"input":"2013-10-30 11:29 PM INFO Processed 78 Records in 2 seconds."}`

    <add method="fromregex" pattern="(?<time>^.{19}) (?<level>TRACE|DEBUG|INFO|WARN|ERROR)[^\d]*(?<records>\d*)[^\d]*(?<seconds>\d*)">
      <fields>
        <add name="time" type="datetime"/>
        <add name="level"/>
        <add name="records" type="int"/>
        <add name="seconds" type="int"/>
      </fields>
    </add>

Output: `{"time":"2013-10-30 11:29 PM","level":"INFO","records":78,"seconds":2}`

### From XML

XML, or extensible markup language, is another way to exchange data in a human readable format.  The From XML transform expects a valid line of XML, and produces one or more separate fields as output.  You must define the fields collection.  Each field needs a name at the very least.  There are two specific field attributes related to XML:

* node-type : may be `element`, or `attribute`.  The default is `element`.
* read-inner-xml : may be `true`, or `false`.  The default is `true`.

If xml is:
`<order><id>1</id><total>7.25</total><lines><line product="1"/><line product="2"/></lines></order>`

Input: `{"input":xml}`

    <add method="fromxml" >
      <fields>
        <add name="id" type="int32" />
        <add name="total" type="decimal" />
        <add name="lines" read-inner-xml="false" />
      </fields>
    </add>

Output: `{"id":1,"total":7.25,"lines":"<lines><line product="1"/><line product="2"/></lines>"}`

If you want the nested `<lines/>` collection to produce multiple records, you must add a second From XML transform to the `lines` field:

    <add method="fromxml" >
      <fields>
        <add name="product" type="int32" node-type="attribute" />
      </fields>
    </add>

Output:

    {"id":1,"total":7.25,"product":1}
    {"id":1,"total":7.25,"product":2}

Refer to [w3schools XML](http://www.w3schools.com/xml/) to learn more about XML.  Currently, the From XML transform handles elements, OR attributes at one time, but not mixed.

### Get Hash Code

The Get Hash Code transform produces an integer from a given string or object.  If you pass the same value into it on the same computer, it will produce the same integer every time.  Get Hash Code operates on one field's value.  If you want to get a hash code for multiple fields, use it on the output of a Concat transform.

Input: `{"input":"test"}`

    <add method="gethashcode" />

Output: `{"output":-871206010}`

Input: `{"input":"test","input2":"test2"}`

    <add method="concat">
       <parameters>
          <add field="input"/>
          <add field="input2"/>
       </parameters>
    </add>
    <add method="gethashcode" />

Output: `{"output":999191952}`

### Insert

If you want to insert some text into some other text at a certain point, use this transform.  If you specify an (zero-based) index greater than the number of characters in the text, it will just pass the text through.

Input: `{"input":"Insertere"}`

    <add method="insert" index="6" value=" H" />

Output: `{"output":"Insert Here"}`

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