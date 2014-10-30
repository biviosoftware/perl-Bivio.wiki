Most frameworks offer a command to bootstrap a project quickly.  Here's ours.

```
$ b_env ProjEx
$ bivio copy to <NewProject> <np> <"Some Corp, Inc.">
```

Pick good names for the arguments to 
`bivio copy to`
 command.  Our convention is to choose <NewProject> from the domain name of the application.  For example: Boltage (www.boltage.org), or ImpactOnEducation (www.impactoneducation.org)

Having run that command you'll now have the following files:

```
$ cd ~/src/perl/NewProject
$ find . | sort
```
.
./BConf.pm
./Delegate
./Delegate/TaskId.pm
./Delegate/TypeError.pm
./Facade
./Facade/NewProject.pm
./files
./files/newproject
./files/newproject/ddl
./files/newproject/ddl/np-constraints.sql
./files/newproject/ddl/np-sequences.sql
./files/newproject/ddl/np-tables.sql
./files/newproject/plain
./files/newproject/plain/i
./files/newproject/plain/i/change.gif
./files/newproject/plain/i/date_picker.gif
./files/newproject/plain/i/dot.gif
./files/newproject/plain/i/favicon.ico
./files/newproject/plain/i/folder_collapsed.gif
./files/newproject/plain/i/folder_empty.gif
./files/newproject/plain/i/folder_expanded.gif
./files/newproject/plain/i/leaf_file.gif
./files/newproject/plain/i/leaf_file_locked.gif
./files/newproject/plain/i/logo.gif
./files/newproject/plain/i/magnifier.gif
./Test
./Test/NewProject.pm
./Test/t
./Test/t/base.btest
./UIXHTML
./UIXHTML/ViewShortcuts.pm
./Util
./Util/SQL.pm
./View
./View/Base.pm
```

Now you can run:
```
$ b_env NewProject
$ bivio SQL init_dbms
created database 'np<user>'
$ bivio SQL create_test_db
$ $ b-httpd run
Starting: /usr/sbin/httpd -X -d /home/<user>/src/perl/TestProject/files/httpd -f /
home/<user>/src/perl/TestProject/files/httpd/httpd5575.conf on port 8000
```

And visit the webpage <http://localhost:8000>
