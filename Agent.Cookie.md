## Agent.Cookie: Cookies and Authentication

Incoming HTTP Cookie processing is done when the Dispatcher creates the HTTP Request. Once the cookie is decrypted and parsed, any module which registered with HTTP Cookie receives a callback to do additional processing.

Model.UserLoginForm uses the cookie values to load the user from the database and validate their password. If successful, the HTTP Request auth_user is set.

[![Cookie sequence diagram](images/cookie.png)](images/cookie.png)
_(Click for larger view)_

### Implementation 
* [Delegate.Cookie](http://www.bivio.biz/src/Delegate.Cookie) _(src)_
* [Model.UserLoginForm](http://www.bivio.biz/src/Model.UserLoginForm) _(src)_
