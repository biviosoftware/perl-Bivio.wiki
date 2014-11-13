## Type

* Provide meta-data to models and widgets

* Map perl values to and from external formats: SQL, HTML, XML, etc.

* Provide functions for comparison, arithmetic, etc.

* Extensive test cases.

* Common base class: [Bivio.Type](http://www.bivio.biz/src/Bivio.Type)

### API points of interest

`from_literal()` -- validate and parse a value from user input, often overridden by subclass

`to_literal()` -- simple formatting a value for presentation to the user

`from_sql_value()` -- parse a value from the database, rarely overridden

`to_sql_value()` -- convert a value to the database representation

`to_html()`

`to_uri()`

`to_xml()`

`compare()`

### Enums  
As an exception to the general rule that types are function libraries, each value in an enum is an object instance.

Enums can be a task item. Calling `execute()` on an enum puts the value on the request with the "Type.&lt;Enum Class>" key.

Enum values automatically generate certain convenience methods. For example, the Gender Enum defined below:

```perl
__PACKAGE__->compile([
    UNKNOWN => [0],
    FEMALE => [1],
    MALE => [2],
]);
```
will have additional methods defined based on the enum values:

```perl
    my($value) = ...;
    // shortcut for Bivio::Type::Gender->equals(Bivio::Type::Gender->FEMALE)
    if ($value->eq_female) {
        ....
    }
```

```perl
    // shortcut for Bivio::Type::Gender->MALE->execute($req);
   Bivio::Type::Gender->execute_male($req)
```

Enums can delegate some or all of their values to the application by deriving from Type.EnumDelegator. For example the Bivio::Auth::Role (or Auth.Role) module defines its Enum values in Bivio::Delegate::Role which most applications will override to provide application specific role.

### Basic Types

* [Type.String](http://www.bivio.biz/src/Type.String)
* [Type.Number](http://www.bivio.biz/src/Type.Number)
* [Type.DateTime](http://www.bivio.biz/src/Type.DateTime)
* [Type.StringArray](http://www.bivio.biz/src/Type.StringArray)
* [Type.FilePath](http://www.bivio.biz/src/Type.FilePath)
* [Type.Enum](http://www.bivio.biz/src/Type.Enum)

### Some Interesting enums

* [Type.UserAgent](http://www.bivio.biz/src/Type.UserAgent)
* [UserAgent.bunit](https://github.com/biviosoftware/perl-Bivio/blob/master/Type/t/UserAgent.bunit)
* [Type.UserState](http://www.bivio.biz/src/Type.UserState)
* [Type.RowTagKey](http://www.bivio.biz/src/Type.RowTagKey)
* [Delegate.RowTagKey](http://www.bivio.biz/src/Delegate.RowTagKey)

Type classes derive from a common Type base class and may form a hierarchy, below is a sample.
[![Type hierarchy](images/type.png)](images/type.png)
_(Click for larger view)_
