Validation is interchangeable with transformation.  However, validation does not transform the input.  Instead, it performs a test on it, and introduces two fields in response.

* result-field
* message-field

The `result-field` is either true, or false.  The `message-field` is only returned in case of failure.  It provides the failure reason.

Most validation methods take these settings:

+ result-field
+ message-field
+ message-template - a template containing tokens that include the field, and/or test value.
+ message-append - true to append the message to the message-field, or false to over-write it.
+ negated - reverses the value of the result-field

Here is a list of the currently implemented validation methods:
+ containscharacters
  + characters
  + contains-characters
    + Any: validation is successful when 1+ characters is present in the test value.
    + All: validation is successful when all characters are present in the test value.
+ datetimerange
+ domain
+ isjson
+ notnull
+ fieldcomparison
+ range
+ regex
+ relativedatetime
+ stringlength
+ typeconversion