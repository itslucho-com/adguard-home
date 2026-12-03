# 9. Query log and statistics

After a day, the dashboard shows what the house tried to reach. *Dashboard → Top blocked domains* (last 24 h) is the most interesting part. At my house, the top one was:

| Domain | What it is |
|---|---|
| `dit.whatsapp.net` | WhatsApp's telemetry: usage and performance data the app sends on its own. WhatsApp says it isn't tied to your number ([WhatsApp FAQ](https://faq.whatsapp.com/538382354780857)). Chats and calls keep working with it blocked. |
| `googleads.g.doubleclick.net` | Google ads |
| `word-telemetry.officeapps.live.com` | Microsoft Word usage data |

## Why does `www.google.com` show up as "blocked"?

It isn't. With **safe search** on (step 10), AdGuard rewrites Google's answer to its safe-search address, and the statistics count that as filtered. In the *Query log*, filter by `www.google.com`: the reason says safe search.

## Keep the log small

The query log records every query and which device made it. That's useful to find what broke, not to watch what everyone does. *Settings → General settings*:

- **Logs configuration:** *Anonymize client IP* ✅ and a short retention (I use 24 hours).
- **Statistics configuration:** the retention you want for the dashboard numbers.
