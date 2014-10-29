## Type

* Provide meta-data to models and widgets (and programmers)

* Map perl values to and from external formats: SQL, HTML, XML, etc.

* Provide functions for comparison, arithmetic, etc.

* Extensive test cases.

### API points of interest

`from_literal()`

`from_sql_value()`

`to_literal()`

`to_string()`

`to_html()`

`to_uri()`

`to_xml()`

`to_sql_value()`

`compare()`

`is_equal()`

`is_password()`

`is_secure_data()`

### Enums  
As an exception to the general rule that types are function libraries, each value in an enum is an object instance.

### Methods compiled for Enums when they're loaded:  
supposing we have an Enum with FOO and BAR as value names:
`is_foo()`

`eq_foo()`

`is_bar()`

`eq_bar()`

### Basic Types

* [Type.String](http://www.bivio.biz/src/Type.String)
* [Type.Number](http://www.bivio.biz/src/Type.Number)
* [Type.DateTime](http://www.bivio.biz/src/Type.DateTime)
* [Type.StringArray](http://www.bivio.biz/src/Type.StringArray)
* [Type.FilePath](http://www.bivio.biz/src/Type.FilePath)
* [Type.Enum](http://www.bivio.biz/src/Type.Enum)

### Some especially interesting enums

* [Agent.TaskId](http://www.bivio.biz/src/Agent.TaskId)
* [Auth.Permission](http://www.bivio.biz/src/Auth.Permission)
* [Auth.Role](http://www.bivio.biz/src/Auth.Role)
* [Auth.RealmType](http://www.bivio.biz/src/Auth.RealmType)

[![Type hierarchy](images/type.png)](images/type.png)
_(Click for larger view)_
