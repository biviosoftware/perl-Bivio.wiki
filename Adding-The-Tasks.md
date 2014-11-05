Now we'll add the task and facade definitions for the first application task.

* Add the following entry to `Delegate/TaskId.pm`
```
        [qw(
            MY_STATUS
            502
            FORUM
            DATA_READ&DATA_WRITE
            Model.MyStatus->execute_load_or_create
            View.MyStatus->my_status
        )],
```

* Update the `Facade/NewProject.pm` file with the changes prefixed with a `>`.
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
>       ['title.MY_STATUS' => 'My-Status'],
    ],
    Task => [
        [HELLO_WORLD_ACTION => '/pub/hello-world'],
>       [MY_STATUS => '?/my-status'],
    ],
});
``` 