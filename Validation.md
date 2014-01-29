Validation is interchangeable with transformation.  However, validation does not transform the input.  Instead, it performs a test on it, and introduces two fields in response.

* result-field
* message-field

The `result-field` is either true, or false.  The `message-field` is only returned in case of failure.  It provides the failure reason.

All validation methods take these settings:

+ result-field
+ message-field
+ message-template - a template containing tokens that include the field, and/or test value.
+ message-append - true to append the message to the message-field, or false to over-write it.
+ negated - reverses intention of the validator (i.e. test for "notnull" negated is test for "null")

Here is a list of the currently implemented validation methods and their additional parameters:

+ containscharacters
  + characters
  + contains-characters
    + Any: validation is successful when 1+ characters is present in the test value.
    + All: validation is successful when all characters are present in the test value.
+ datetimerange
  + lower-bound: a valid string representation of a date
  + lower-bound-type
    + Ignore: Ignore the lower bound
    + Inclusive: Allow values equal to the upper bound
    + Exclusive: Reject values equal to the upper bound
  + upper-bound
  + upper-bound-type
+ domain
  + separator: a character used to separate the values listed in the domain attribute
  + domain: a separator delimited list of values included in the domain
+ notnull
+ fieldcomparison
  + target-field
  + operator
    + Equal
    + NotEqual
    + GreaterThan
    + GreaterThanEqual
    + LessThan
    + LessThanEqual
+ range
  + lower-bound
  + lower-bound-type
  + upper-bound
  + upper-bound-type
+ regex
  + pattern
+ relativedatetime
  + lower-bound: in integer form
  + lower-unit
    + None
    + Second
    + Minute
    + Hour
    + Day
    + Month
    + Year
  + lower-bound-type
  + upper-bound
  + upper-unit
  + upper-bound-type
+ startswith
  + value
+ stringlength
  + lower-bound: in integer form
  + lower-bound-type
  + upper-bound
  + upper-bound-type
+ typeconversion
  + type
+ isjson