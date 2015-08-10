There are some strategies out of the box for your convenience.

#HostName
This strategy uses host header names for the forwarding. If you have multiple DNS names that point to your proxy, you can set the forwarding based on those names.
```javascript
var snp = require('simple-node-proxy');
var strategy = new snp.Strategy.HostName(['name1.example.com','name2.example.com']);
var entry = new snp.Proxy('127.0.0.1', 8081, strategy);
var server = new snp.Server(80);
server.AddProxy(entry);
```
This example sets a server listening to port 80 and forwards the requests with hostnames `name1.example.com` and `name2.example.com` to the same machine on port 8081.

#CookieStrategy
This strategy is useful when you have only one DNS register, say `site.example.com`, and you want multiple apps to respond on the same port.

It works by setting a cookie on the browser, meaning you don't need to change anything on your app to work with this strategy. Once the cookie is set, it will forward the requests to the destination host until the cookie is unset.

```javascript
var snp = require('simple-node-proxy');
var strategy = new snp.Strategy.Cookie({
    cookieName:'MYAPPCOOKIE',
    cookieValue:'MYAPPVALUE',
    registerUrl:'/registerapp',
    unregisterUrl:'/unregisterapp',
    cookiePath:'/',
    //Redirects on successful register
    redirectOnRegisterUrl:'/'   
});
var entry = new snp.Proxy('127.0.0.1', 8081, strategy);
var server = new snp.Server(80);
server.AddProxy(entry);
```

This example sets a server listening to port 80 that sets a cookie if the user accesses the URL `site.example.com/registerapp`. Because the `redirectOnRegisterUrl` is set, it automatically sends a redirect to the desired URL. From now on, all the requests from that browser will redirect to de desired host, until the cookie is unset, either by the URL `site.example.com/unregisterapp` or the user closes the browser.

Here is a list of all the available options:
* **cookieName** The name of the cookie to store
* **cookieValue** The value for the validation process
* **registerUrl** The URL used to register the cookie, must not be used on the destination app
* **unregisterUrl** The URL used to delete the cookie, must not be used on the destination app
* **cookiePath** The path for the cookie to be set
* **cookieDomain** The domain where the cookie will be stored. If not set, assumes the host on the register process. For localhost set 127.0.0.1
* **redirectOnRegisterUrl** If defined, returns 303 status and redirects to URL, else returns 200
* **redirectOnUnregisterUrl** If defined, returns 303 status and redirects to URL, else returns 200
* **expires** If defined, must be a string representation on a date for the cookie expiration, else the cookie is set for one session

# ProxyStrategy

This is the base class for the strategies. If you want to add new strategies you should extend from this class.
```javascript
var strat = require('./lib/strategies/proxy-strategy');
function MyStrategy(userOptn){
    MyStrategy.super_.call(this, check, register, unregister);
    function check(req,res,doneCb){}
    function register(req,res,doneCb){} //optional
    function unregister(req,res,doneCb){} //optional
}
strat.extendTo(MyStrategy);
```
The callback should have the syntax `doneCb(err,value)`, being **value** a boolean indicating the code inside was executed. 

The functions are called in this order:

1. **unregister**
1. **register**
1. **check**

If **unregister** or **register** are not defined, the library assumes a dummy function that uses the callback with **value** set to false, so it executes the next defined function.

**Please note that the `check` function is the one that should contain the code valitating if it should forward the request, the other two may not be needed. When `doneCb` is called with true on this function the server forwards the request.**