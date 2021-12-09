# How it works

`sharedHosting` contains a contact address of a shared hosting service (e.g. blog, etc.).

`abuse_whois` distinguishes it based on a domain of an address.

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

## Rules

- Backblaze (reportphishing@backblaze.com)
- Adobe (hellospark@adobe.com)
- Square (spoof@squareup.com)
- Yola (https://helpcenter.yola.com/hc/en-us/requests/new?ticket_form_id=360001504300)
- Microsoft (https://msrc.microsoft.com/report/abuse)
- Cloudflare (https://www.cloudflare.com/abuse/form)
- WordPress (https://wordpress.com/abuse/)
- Glitch (support@glitch.com)
- Google Cloud (https://support.google.com/code/contact/cloud_platform_report)
- Netlify (fraud@netlify.com)
- Telegram (abuse@telegram.org)
- Replit (contact@repl.it)
- Bitly (https://bitly.is/reporting-abuse)
- Jimdo (https://jimdo-legal.zendesk.com/hc/en-us/requests/new?ticket_form_id=239123)
- GoDaddy (https://supportcenter.godaddy.com/AbuseReport)
- 000webhost (https://www.000webhost.com/report-abuse)
- SoftLayer (abuse@softlayer.com)
- Notion (https://www.notion.so/Report-inappropriate-content-9feb9f2f9d8c40b1b7d289b155907de0)
- Bitly (https://bitly.is/reporting-abuse)
- ChangeIP (https://www.changeip.com/contact-us.php)
- Google Sites (https://support.google.com/docs/answer/2463296?hl=en-GB#zippy=%2Cgoogle-sites)

## How to write a rule

Create a rule (YAML file) like the above and put that to `./abuse_whois/matchers/shared_hosting/rules`.

