## PropertyModel

* Abstracts a single SQL table

* Each column designates a Type and Constraint

* CRUD (create, read, update, delete) built off the meta-data, but often overridden for defaults

* Most models are owned by a realm, and therefore have a realm_id field

### API points of interest

`create()` (and variations, including update)  
`create_or_update()`  
`unauth_create_or_update()`  
`unauth_create_or_update_keys()`  
`update()`

`delete()` (and variations)  
`delete_all()`  
`unauth_delete()`  
`execute_unauth_delete_this()`

`load()` (and variations)  
`load()`  
`load_for_auth_user()`  
`unsafe_load()`  
`unsafe_load_first()`  
`unsafe_load_parent_from_request()`  
`unsafe_load_this_from_request()`  
`unauth_load()`  
`unauth_load_or_die()`  
`unauth_load_parent_from_request()`  
`unauth_load_self()`  
`unauth_load_this_from_request()`  
`execute_load()`  
`execute_load_parent()`  
`execute_load_this()`  
`execute_unauth_load_this()`

`iteration()` (and variations)  
`iterate_start()`  
`unauth_iterate_start()`  
`iterate_next_and_load()`  
`iterate_next_and_load_new()`

### Examples

* [Model.Website](http://www.bivio.biz/src/Model.Website)
* [Model.Motion](http://www.bivio.biz/src/Model.Motion)
* [Model.Email](http://www.bivio.biz/src/Model.Email)
* [Model.Lock](http://www.bivio.biz/src/Model.Lock)
* [Model.RowTag](http://www.bivio.biz/src/Model.RowTag)
* [Model.Forum](http://www.bivio.biz/src/Model.Forum)

[![PropertyModel sequence diagram](images/propertymodel.png)](images/propertymodel.png)
_(Click for larger view)_
