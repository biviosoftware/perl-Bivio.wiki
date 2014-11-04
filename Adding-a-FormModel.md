Now we'll add a FormModel to the `HELLO_WORLD` task created in the [previous item](Hello-World-View).

* Modify Delegate/TaskId.pm, add the lines prefixed with `>`.
```
	[qw(
            HELLO_WORLD_VIEW
            502
            FORUM
            DATA_READ
>           Model.HelloWorldForm
            View.HelloWorld->hello_world
>           next=HELLO_WORLD_VIEW
>           cancel=SITE_ROOT
        )],
```

* Create a new file Model/HelloWorldForm.
```
package NewProject::Model::HelloWorldForm;
use strict;
use Bivio::Base 'Biz.FormModel';

our($VERSION) = sprintf('%d.%02d', q$Revision: 0.0$ =~ /\d+/g);

sub internal_initialize {
    my($self) = @_;
    return $self->merge_initialize_info($self->SUPER::internal_initialize, {
	version => 1,
        visible => [
            'RealmOwner.display_name',
        ],
    });
}

1;
```

* Modify View/HelloWorld.pm, replacing the `hello_world` method.
```
sub hello_world {
    my($self) = @_;
    return $self->internal_body(
        Join([
	    String('Here is the view content.'),
            vs_simple_form('HelloWorldForm', [
                'RealmOwner.display_name',
            ]),
        ]),
    );
}
```