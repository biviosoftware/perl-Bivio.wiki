"'Tis but thy name that is my enemy;
...
What's in a name? that which we call a rose
By any other name would smell as sweet
"

Love transcends, and conflicting names can still be fatal.

### Interlocken Loops of Death

![Naming](http://www.bivio.biz/bopdocs/bp/Naming-loops-of-death-300.gif)

[\[Google Map\]](http://maps.google.com/maps?ll=39.929,-105.127)

### URIs

* the general pattern in bOP: &lt;domain>/&lt;realm>/&lt;task>/&lt;path_info>?&lt;query>

  * domain: directs parser to a [UI/Facade](UI.Facade) with task map

  * realm: is a subset of data, users, permissions (data context)

  * task: a unit of work looked up by uri (or part of email address, or ...)

  * path_info: data for task, if task accepts/wants it

  * query: parameters to ListModel, usually ([SQL.ListQuery](http://www.bivio.biz/src/SQL.ListQuery))

  * &lt;task>

* Controlling the name space let us change the name of "wiki" in the URIs for one customer.

* Centralization allows interesting tricks:

  * [/my-site](http://www.bivio.biz/my-site)

  * [/my/users](http://www.bivio.biz/bopdocs/users)

  * [/Amazon-Does-This-So-Can-We-/bp/intro](http://www.bivio.biz/Amazon-Does-This-So-Can-We-/bp/intro) *[new\]*

### Classes, Packages, AUTOLOAD

* Bivio::Type::Integer is not overridable, Type.Integer

* Type.Integer is like an "interface" in Java, but maps
to exactly one package for a given app

* For convenience, found packages are aliased:

```
my($_CL) = b_use('IO.ClassLoader');
```

* &lt;map>.&lt;class> enables "little languages": Type_Date('4/13/2010')

* AUTOLOAD is map-less context for names:

  * [Unit Tests](http://www.bivio.biz/f/bOP/tests/Bivio/Type/t/Array.bunit)

  * [Acceptance Tests](http://www.bivio.biz/f/bOP/tests/Bivio/PetShop/Test/t/login.btest)

  * [Views](http://www.bivio.biz/src/View.Error)

### [UNIVERSAL->instance_data_index](http://www.bivio.biz/src/Bivio.UNIVERSAL)

* Perl inheritance breaks encapsulation (no data hiding along hierarchy).  
bOP objects protect against some violations of encapsulation.

* bOP objects are blessed array_refs 
which is partitioned dynamically along the class lineage

* The "name" is called an Instance Data Index

`my($_IDI) = __PACKAGE__->instance_data_index`

When the the package is loaded, classes get their $_IDI once,
and yes, we only support single inheritance

* An class then access its instance data as follows:

```
sub some_method {
    my($self) = @_;
    my($fields) = $self->[$_IDI] ||= {};
}
```

* Instance data slots are usually hashes but need not be

### [Collection.Attributes](http://www.bivio.biz/src/Collection.Attributes)

* Most classes in bOP inherit from Collection.Attributes

* Attributes provide put/get API like Java Beans but unlike a Bean,
values are easily manipulated

* Attributes are used for inter-class communication

* Unlike instance data, the name space is flat

* Widgets are configured with them

* Models load values into them

* Request use them as a shared data context

* Views follow them for inheritance

### [Database Primary Keys](http://www.bivio.biz/src/Type.PrimaryId)

* Most data has primary key called a PrimaryId

* A PrimaryId is a globally unique name for that row, partitioned 
by instance id (sequenced), type (user, club, file), database (scalability),
and mistake integer (version)
* [Type.PrimaryId](http://www.bivio.biz/src/Type.PrimaryId)

### Other examples

* [UI/Facade](UI.Facade) keys

* method names (see examples in [Biz/Model](Biz.Model) and [Biz/ListModel](Biz.ListModel))

* BConf files use their package name for the hash key
