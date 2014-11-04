Below are the steps to create simple task which returns "Hello World!" as a text/plain document. First, a new task named `HELLO_WORLD_ACTION` will be added to the project's Facade and to the project TaskId definition.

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
    ],
>   Task => [
>       [HELLO_WORLD_ACTION => '/pub/hello-world'],
>   ],
});
```

* Modify Delegate/TaskId.pm
```
sub get_delegate_info {
    my($proto) = @_;
    return $proto->merge_task_info(@{$proto->standard_components}, [
>       [qw(
>           HELLO_WORLD_ACTION
>           501
>           GENERAL
>           ANYBODY
>           Action.HelloWorld
>       )],
    ]);
}
```

* Add Action/HelloWorld.pm
```
package NewProject::Action::HelloWorld;
use strict;
use Bivio::Base 'Biz.Action';

sub execute {
    my($proto, $req) = @_;
    my($reply) = $req->get('reply');
    $reply->set_output_type('text/plain');
    $reply->set_output(\('Hello World!'));
    return;
}

1;
```

Now start the webserver and point the browser to http://localhost:8000/pub/hello-world or run wget from the command line.
```
$ b-httpd run
```
```
$ wget -q -O - --save-headers http://localhost:8000/pub/hello-world
HTTP/1.1 200 OK
Date: Tue, 04 Nov 2014 18:32:44 GMT
Server: Apache/2.2.15 (CentOS) DAV/2 mod_ssl/2.2.15 OpenSSL/1.0.1e-fips mod_perl/2.0.7 Perl/v5.16.3
Connection: close
Content-Length: 12
Set-Cookie: NP=UmFuZG9tSVay87qEUmL-fzydmZT0Lw4QOYMh*8Cpwry12Z-tX*V4tHpsjekUUn5S; path=/; expires=Thu, 15 Apr 2020 20:00:00 GMT; HttpOnly
Cache-Control: private
Content-Type: text/plain

Hello World!
```