Most frameworks offer a command to bootstrap a project quickly.  Here's ours.

```
$ cd ~/src/perl/ProjEx
$ export BCONF=~/bconf/projex.bconf
$ bivio copy to <NewProject> <np> <"Some Corp, Inc.">
```

Pick good names for the arguments to 
`bivio copy to`
 command.  Our convention is to choose <NewProject> from the domain name of the application.  For example: Freiker (www.freiker.org), or ImpactOnEducation (www.impactoneducation.org)

Having run that command you'll now have the following files:

```
$ cd ~/src/perl/NewProject
$ find . -name CVS -prune -o -print
.
./BConf.pm
./Delegate
./Delegate/TaskId.pm
./Delegate/TypeError.pm
./Facade
./Facade/Groups.pm
./files
./files/ddl
./files/ddl/bOP-constraints.sql
./files/ddl/bOP-sequences.sql
./files/ddl/bOP-tables.sql
./files/ddl/gw-constraints.sql
./files/ddl/gw-sequences.sql
./files/ddl/gw-tables.sql
./files/ddl/site
./files/ddl/site/Public
./files/ddl/site/Public/Wiki
./files/ddl/site/Public/Wiki/StartPage
./files/groups
./files/plain
./files/plain/i
./files/plain/i/change.gif
./files/plain/i/dot.gif
./files/plain/i/favicon.ico
./files/plain/i/folder_collapsed.gif
./files/plain/i/folder_expanded.gif
./files/plain/i/leaf_file.gif
./files/plain/i/leaf_file_locked.gif
./files/plain/i/logo.gif
./files/plain/i/magnifier.gif
./Test
./Test/Groups.pm
./Test/t
./Test/t/base.btest
./Util
./Util/gw-sql
./Util/SQL.pm
./View
./View/Base.pm
./ViewShortcuts.pm
```
