Adding a View requires a few extra steps.

* Modify Facade/NewProject.pm
```
__PACKAGE__->new({
    uri => 'npx',
    http_host => 'www.npx.com',
    mail_host => 'npx.com',
    is_production => 1,
    Text => [
        [site_name => q{Some Corp, Inc.}],
        [site_copyright => q{Some Corp, Inc.}],
        [home_page_uri => '/bp'],
>       ['title.HELLO_WORLD_VIEW' => 'Hello World Task'],
    ],
    Task => [
        [HELLO_WORLD_ACTION => '/pub/hello-world'],
>       [HELLO_WORLD_VIEW => '?/hello-world'],
    ],
});
```

* Add an Task definition to the TaskId.pm file. The definition below operates in a `FORUM` realm and requires the `DATA_READ` permission to execute. Forum guests, members and administrators all have the `DATA_READ` permission.
```
        [qw(
            HELLO_WORLD_VIEW
            502
            FORUM
            DATA_READ
            View.HelloWorld->hello_world
        )],
```

* Create a new file View/HelloWorld.pm
```
package NewProject::View::HelloWorld;
use strict;
use Bivio::Base 'View.Base';
b_use('UI.ViewLanguageAUTOLOAD');

sub hello_world {
    my($self) = @_;
    return $self->internal_body(
        String('Here is the view content.'),
    );
}

1;
```

Now point your web browser to <http://localhost:8000/site/hello-world> and you will execute the task with the `site` forum. You can log in with username `adm` and the password `password`, if necessary.
