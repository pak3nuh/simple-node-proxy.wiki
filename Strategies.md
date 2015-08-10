There are some strategies out of the box for your convenience.

#HostName
This strategy uses host header names for the forwarding. If you have multiple DNS names that point to your proxy, you can set the forwarding based on those names.
```javascript

```

#CookieStrategy
This strategy is useful when you have only one DNS register, say site.example.com, and you want multiple apps to respond on the same port.

It sets a cookie on the browser, meaning you don't need to change anything on your app to work with this strategy. Once the cookie is set, it will forward the requests to the destination host until the cookie is unset.