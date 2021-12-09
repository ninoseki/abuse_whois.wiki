## How it works

`registrar` and `hostingProvider` are distinguished based on `whois`. 

In general, `abuse_whois` uses an abuse contact in a whois response. But that behavior can be overridden by a rule like the following:

```
contact:
  provider: Cloudflare
  address: https://www.cloudflare.com/abuse/form
keywords:
  - abuse@cloudflare.com
```

This rule suggests to use `https://www.cloudflare.com/abuse/form` to report if a whois response contains one of the `keywords` (`abuse@cloudflare.com`). 

## Rules

`abuse_whois` has the following static rules:

- Registrar.eu (https://abuse.registrar.eu)
- Orange (abuse-dept@orangewebsite.com)
- Cloudflare (https://www.cloudflare.com/abuse/form)
- name.com (https://www.name.com/abuse)
- Tucows (https://tucowsdomains.com/report-abuse/)
- Namesilo (https://www.namesilo.com/report_abuse.php or https://new.namesilo.com/phishing_report.php)
- PublicDomainRegistry (https://publicdomainregistry.com/process-for-handling-abuse/)
- Namecheap (https://support.namecheap.com/index.php?/Tickets/Submit)
- GoDaddy (https://supportcenter.godaddy.com/AbuseReport)
- Hostinger (abuse@hostinger.com)
- DigitalOcean (https://www.digitalocean.com/company/contact/#abuse)

## How to write a rule

Create a rule (YAML file) like the above and put that to `./abuse_whois/matchers/whois/rules`.