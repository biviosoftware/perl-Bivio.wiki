Now we'll create the ListModel used by the admin task to show all the Forum's users and their status.

* Create the file `Model/MyStatusList.pm`. ListModels define the relationship between PropertyModels for querying lists of data.
```perl
package NewProject::Model::MyStatusList;
use strict;
use Bivio::Base 'Biz.ListModel';

sub internal_initialize {
    my($self) = @_;
    # Defines the list properties and PropertyModel relationship
    return $self->merge_initialize_info($self->SUPER::internal_initialize, {
        version => 1,
        order_by => [
            'MyStatus.modified_date_time',
            'User.last_name_sort',
            'User.first_name_sort',
            'MyStatus.status_code',
        ],
        other => [
            # joins the User and MyStatus table
            ['User.user_id', 'MyStatus.user_id'],
            'User.first_name',
            'User.last_name',
            'MyStatus.status_comment',
        ],
        primary_key => [
            'User.user_id',
        ],
        auth_id => ['MyStatus.realm_id'],
    });
}

1;
```

* And the FormModel, `Model/MyStatusForm.pm`. FormModels provide business logic for user-submitted input.
```perl
package NewProject::Model::MyStatusForm;
use strict;
use Bivio::Base 'Biz.FormModel';

sub execute_empty {
    my($self) = @_;
    # called when the form is first shown to populate the initial values
    $self->load_from_model_properties($self->req('Model.MyStatus'));
    return;
}

sub execute_ok {
    my($self) = @_;
    # called when the form is posted, update the PropertyModel
    $self->req('Model.MyStatus')->update(
        $self->get_model_properties('MyStatus'),
    );
    return;
}

sub internal_initialize {
    my($self) = @_;
    # form field definition
    return $self->merge_initialize_info($self->SUPER::internal_initialize, {
        version => 1,
        visible => [
            {
                name => 'MyStatus.status_code',
                # don't allow the UNKNOWN enum case to be selected
                constraint => 'NOT_ZERO_ENUM',
            },
            'MyStatus.status_comment',
        ],
    });
}

1;
```
