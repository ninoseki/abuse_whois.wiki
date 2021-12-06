`registrar` and `hostingProvider` are distinguished based on whois. 

In general, an abuse contact in a whois response is used. But that behavior can be overridden by a rule like the following:

```
contact:
  provider: Cloudflare
  address: https://www.cloudflare.com/abuse/form
keywords:
  - abuse@cloudflare.com
```

This rule suggests to use `https://www.cloudflare.com/abuse/form` to report if a whois response contains one of the `keywords` (`abuse@cloudflare.com`). 

## How to write a rule

Create a rule (YAML file) like the above and put that to `./abuse_whois/matchers/whois/rules`.