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
$ find . -name CVS -prune -o -print | sort
.
./Action
./BConf.pm
./Delegate
./Delegate/TaskId.pm
./Delegate/TypeError.pm
./Facade
./Facade/Test123.pm
./files
./files/ddl
./files/ddl/site
./files/ddl/site/Public
./files/ddl/site/Public/Wiki
./files/ddl/site/Public/Wiki/StartPage
./files/ddl/t123-constraints.sql
./files/ddl/t123-sequences.sql
./files/ddl/t123-tables.sql
./files/plain
./files/plain/f
./files/plain/i
./files/plain/i/change.gif
./files/plain/i/date_picker.gif
./files/plain/i/dot.gif
./files/plain/i/favicon.ico
./files/plain/i/folder_collapsed.gif
./files/plain/i/folder_empty.gif
./files/plain/i/folder_expanded.gif
./files/plain/i/leaf_file.gif
./files/plain/i/leaf_file_locked.gif
./files/plain/i/logo.gif
./files/plain/i/magnifier.gif
./files/test123
./files/view
./files/view/site_root
./files/view/site_root/hm
./Model
./Test
./TestLanguage
./Test/t
./Test/t/base.btest
./Test/Test123.pm
./Type
./UI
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
