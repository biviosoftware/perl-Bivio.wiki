In this step, we'll add the PropertyModel and its database schema, along with the My-Status enum type.

* First we define the Model.MyStatus as a new file Model/MyStatus.pm. The MyStatus model derives from [Model.RealmBase](http://www.bivio.biz/src/Model.RealmBase) which provides support for automatically updating the user_id and modified_date_time fields.

```perl
package NewProject::Model::MyStatus;
use strict;
use Bivio::Base 'Model.RealmBase';

sub internal_initialize {
    my($self) = @_;
    return $self->merge_initialize_info($self->SUPER::internal_initialize, {
        version => 1,
        table_name => 'my_status_t',
        columns => {
            realm_id => ['RealmOwner.realm_id', 'PRIMARY_KEY'],
            user_id => ['User.user_id', 'PRIMARY_KEY'],
            status_code => ['Type.MyStatusCode', 'NOT_NULL'],
            status_comment => ['Text', 'NOT_NULL'],
            modified_date_time => ['DateTime', 'NOT_NULL'],
        },
        auth_user_id => 'user_id',
    });
}

1;
```

* Next we add the database schema definition to the files/npx/ddl/np-tables.sql
```sql
CREATE TABLE my_status_t (
  realm_id NUMERIC(18) NOT NULL,
  user_id NUMERIC(18) NOT NULL,
  status_code NUMERIC(2) NOT NULL,
  status_comment VARCHAR(500) NOT NULL,
  modified_date_time DATE NOT NULL,
  CONSTRAINT my_status_t1 PRIMARY KEY(realm_id, user_id)
)
/
```

* And database constraints, files/npx/ddl/np-constraints.sql
```sql
ALTER TABLE my_status_t
  ADD CONSTRAINT my_status_t2
  FOREIGN KEY (realm_id)
  REFERENCES realm_owner_t(realm_id)
/
CREATE INDEX my_status_t3 ON my_status_t (
  realm_id
)
/
ALTER TABLE my_status_t
  ADD CONSTRAINT my_status_t4
  FOREIGN KEY (user_id)
  REFERENCES user_t(user_id)
/
CREATE INDEX my_status_t5 ON my_status_t (
  user_id
)
/
```

* Then we create the new enum Type.MyStatusCode, creating the file Type/MyStatusCode.pm
```perl
package NewProject::Type::MyStatusCode;
use strict;
use Bivio::Base 'Type.Enum';

__PACKAGE__->compile([
    UNKNOWN => 0,
    AWAY => 1,
    BUSY => 2,
    IDLE => 3,
    OFFLINE => 4,
]);

1;
```