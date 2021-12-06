`sharedHosting` contains a contact address of a shared hosting service (e.g. blog, etc.).

It is distinguished based on a domain of an address.

For example, here is a rule for Blogger.

```yaml
contact:
  provider: Blogger
  address: https://support.google.com/blogger/answer/76315
base_domains:
  - blogger.com
  - blogspot.com
```

It is applied if an address ends with `blogger.com` or `blogspot.com`.

## How to write a rule

Create a rule (YAML file) like the above and put that to `./abuse_whois/matchers/shared_hosting/rules`.

