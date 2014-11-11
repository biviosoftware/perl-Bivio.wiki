Most frameworks offer a command to bootstrap a project quickly.  Here's ours.

```bash
$ b_env ProjEx
$ bivio Copy to NewProject np "Some Corp, Inc."
```

This creates an application named "NewProject" owned by "Some Corp, Inc" with an internal prefix of "np".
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
./files/newproject
./files/newproject/ddl
./files/newproject/ddl/np-constraints.sql
./files/newproject/ddl/np-sequences.sql
./files/newproject/ddl/np-tables.sql
./files/newproject/plain
./files/newproject/plain/f
./files/newproject/plain/f/css
./files/newproject/plain/f/css/bootstrap.min.css
./files/newproject/plain/i
./files/newproject/plain/i/change.gif
./files/newproject/plain/i/dot.gif
./files/newproject/plain/i/favicon.ico
./files/newproject/plain/i/folder_collapsed.gif
./files/newproject/plain/i/folder_empty.gif
./files/newproject/plain/i/folder_expanded.gif
./files/newproject/plain/i/leaf_file.gif
./files/newproject/plain/i/leaf_file_locked.gif
./files/newproject/plain/i/logo.gif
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
$ bivio SQL init_dbms
$ bivio Project link_facade_files
$ bivio SQL create_test_db
$ bivio HTTPD run
Starting: /usr/sbin/httpd -X -d /home/<user>/src/perl/TestProject/files/httpd -f /
home/<user>/src/perl/TestProject/files/httpd/httpd5575.conf on port 8000
```

And visit the webpage <http://localhost:8000>

---
The homepage will appear with a place-holder wiki page.

[![Some Corp screenshopt](images/some-corp1.png)](images/some-corp1.png)

---
Select the "Register" link, followed by the "Already registered" link
to view the Login page.

[![Some Corp login](images/some-corp2.png)](images/some-corp2.png)

---
Login using the email "adm" and password "password". You will then
arrive at the main Web Site wiki page with access to the standard BOP applications.

[![Some Corp login](images/some-corp3.png)](images/some-corp3.png)

---
Below is the table structure for the standard applications.

[![bivio database](images/bivio-tables.png)](images/bivio-tables.png)
_(Click for larger view)_
