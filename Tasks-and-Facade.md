The Task and Facade files tie all the application pieces together. The Task definition provides the application entry point, execution items and the permissions required to run the task. The Facade defines the application URIs and model field labels.

* Add the entries below to the `Delegate/TaskId.pm` file.
```perl
        [qw(
            MY_STATUS
            502
            FORUM
            DATA_READ
            Model.MyStatus->execute_load_or_create_for_auth_user
            View.MyStatus->my_status
        )],
        [qw(
            MY_STATUS_UPDATE
            503
            FORUM
            DATA_READ
            Model.MyStatus->execute_load_or_create_for_auth_user
            Model.MyStatusForm
            View.MyStatus->my_status_update
            next=MY_STATUS
        )],
        [qw(
            MY_STATUS_ADMIN_LIST
            504
            FORUM
            ADMIN_READ
            Model.MyStatusList->execute_load_page
            View.MyStatus->my_status_admin_list
        )],
```

* And update the `Facade/NewProject.pm` file with the URL and field labels.
```
__PACKAGE__->new({
    uri => 'newproject',
    http_host => 'www.newproject.com',
    mail_host => 'newproject.com',
    is_production => 1,
    Text => [
        [site_name => q{Some Corp, Inc.}],
        [site_copyright => q{Some Corp, Inc.}],
        [home_page_uri => '/bp'],
>       [[qw(title xlink)] => [
>           MY_STATUS => 'My-Status',
>           MY_STATUS_UPDATE => 'Update My-Status',
>           MY_STATUS_ADMIN_LIST => 'Admin Status List'
>       ]],
>       [MyStatus => [
>           status_code => 'Status Code',
>           status_comment => 'Comment',
>           modified_date_time => 'Last Modified',
>       ]],
    ],
    Task => [
        [HELLO_WORLD_ACTION => '/pub/hello-world'],
>       [MY_STATUS => '?/my-status'],
>       [MY_STATUS_UPDATE => '?/my-status-update'],
>       [MY_STATUS_ADMIN_LIST => '?/my-status-list'],
    ],
});
```