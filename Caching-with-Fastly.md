##Avatar caching service and its configuration 

###About Fastly

[Read more about the Fastly](https://docs.fastly.com/guides/basic-concepts/how-fastlys-cdn-service-works)

###DNS
DNS: Requires an Alias or CNAME from the fastly TLS domain to the backend domain. In our case, this is:

```

```

Lastly level of service includes one TLS domain (what you serve out of)

First levels do not have a TLS domain. If you want secure connections, make sure you have TLS!



