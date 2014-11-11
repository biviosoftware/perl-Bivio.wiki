Finally, we'll write an acceptance test which tests the three pages.

* Add the file `Test/t/my-status.btest`
```perl
test_setup('NewProject');
home_page();
login_as('adm');
visit_uri('/site/my-status');
follow_link('update_my_status');
test_deviance('supply a value for status code');
submit_form({
    status => 'Select Status',
    comment => 'my comment',
});
test_conformance();
submit_form({
    status => 'Offline',
});
verify_text('my comment');
follow_link('admin_status_list');
verify_table('Last Modified', [
    ['Comment'],
    ['my comment'],
]);
```

* Then start the webserver and run the test in a separate shell.
```
$ b_env NewProject
$ bivio HTTPD run
```

```
$ b_env NewProject
$ bivio Test acceptance Test/t/my-status.btest
     my-status.btest: PASSED
Output:
  1..1
  1 ok
All (1) tests PASSED
```

All of the files modified for this tutorial can be found here:

[my-status-application-files.tgz](images/my-status-application-files.tgz)
