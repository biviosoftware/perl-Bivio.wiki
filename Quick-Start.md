Most frameworks offer a command to bootstrap a project quickly.  Here's ours.

```bash
$ b_env ProjEx
$ bivio Copy to NewProject np "Some Corp, Inc."
```

Pick good names for the arguments to 
`bivio copy to`
 command.  Our convention is to choose <NewProject> from the domain name of the application.  For example: Boltage (www.boltage.org), or ImpactOnEducation (www.impactoneducation.org)

Having run that command you'll now have the following files:

```bash
$ cd ~/src/perl/NewProject
$ find . | sort
.
./BConf.pm
./Delegate
./Delegate/TaskId.pm
./Delegate/TypeError.pm
./Facade
./Facade/NewProject.pm
./files
./files/npx
./files/npx/ddl
./files/npx/ddl/np-constraints.sql
./files/npx/ddl/np-sequences.sql
./files/npx/ddl/np-tables.sql
./files/npx/plain
./files/npx/plain/f
./files/npx/plain/f/css
./files/npx/plain/f/css/bootstrap.min.css
./files/npx/plain/i
./files/npx/plain/i/change.gif
./files/npx/plain/i/dot.gif
./files/npx/plain/i/favicon.ico
./files/npx/plain/i/folder_collapsed.gif
./files/npx/plain/i/folder_empty.gif
./files/npx/plain/i/folder_expanded.gif
./files/npx/plain/i/leaf_file.gif
./files/npx/plain/i/leaf_file_locked.gif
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
```bash
$ b_env NewProject
$ bivio Project link_facade_files
$ bivio SQL init_dbms
$ bivio SQL create_test_db
$ bibio HTTPD run
Starting: /usr/sbin/httpd -X -d /home/<user>/src/perl/TestProject/files/httpd -f /
home/<user>/src/perl/TestProject/files/httpd/httpd5575.conf on port 8000
```

And visit the webpage <http://localhost:8000>
