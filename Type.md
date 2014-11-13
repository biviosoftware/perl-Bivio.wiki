## Type

* Provide meta-data to models and widgets

* Map perl values to and from external formats: SQL, HTML, XML, etc.

* Provide functions for comparison, arithmetic, etc.

* Extensive test cases.

* Common base class: [Bivio.Type](http://www.bivio.biz/src/Bivio.Type)

### API points of interest

`from_literal()` -- validate and parse a value from user input, often overridden by subclass

`to_literal()` -- format a value for presentation to the user

`from_sql_value()` -- parse a value from the database, rarely overridden

`to_sql_value()` -- convert a value to the database representation

`to_html()`

`to_uri()`

`to_xml()`

`compare()`

### Enums  
As an exception to the general rule that types are function libraries, each value in an enum is an object instance.

### Methods compiled for Enums when they're loaded:  
supposing we have an Enum with FOO and BAR as value names:

`eq_foo()`

`eq_bar()`

For example, MyEnum->BAR->equals(MyEnum->BAR) is equivalent to MyEnum->BAR->eq_bar.

`execute_foo()`

`execute_bar()'

For example, MyEnum->BAR->execute($req) is equivalent to MyEnum->execute_bar($req).

### Basic Types

* [Type.String](http://www.bivio.biz/src/Type.String)
* [Type.Number](http://www.bivio.biz/src/Type.Number)
* [Type.DateTime](http://www.bivio.biz/src/Type.DateTime)
* [Type.StringArray](http://www.bivio.biz/src/Type.StringArray)
* [Type.FilePath](http://www.bivio.biz/src/Type.FilePath)
* [Type.Enum](http://www.bivio.biz/src/Type.Enum)

### Some Interesting enums

* [Agent.TaskId](http://www.bivio.biz/src/Agent.TaskId)
* [Auth.Permission](http://www.bivio.biz/src/Auth.Permission)
* [Auth.Role](http://www.bivio.biz/src/Auth.Role)
* [Auth.RealmType](http://www.bivio.biz/src/Auth.RealmType)

[![Type hierarchy](images/type.png)](images/type.png)
_(Click for larger view)_
