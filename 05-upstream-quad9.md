# 5. Upstream: encrypted Quad9

The **upstream** is who AdGuard asks about whatever it doesn't block.

## The default doesn't block anything

AdGuard Home comes with `https://dns10.quad9.net/dns-query`. That's Quad9's **unsecured** service (`9.9.9.10`): no malware blocking. Check *Settings → DNS settings → Upstream DNS servers* in your version.

Change it to the regular Quad9, which also blocks malware and phishing domains and validates DNSSEC, over **two encrypted protocols** (DNS-over-HTTPS and DNS-over-TLS). Your internet provider no longer sees what you look up.

*Settings → DNS settings → Upstream DNS servers* ([`config/adguard/upstreams.txt`](config/adguard/upstreams.txt)):

```
https://dns.quad9.net/dns-query
tls://dns.quad9.net
```

*Bootstrap DNS servers* (the plain addresses AdGuard uses to find `dns.quad9.net` the first time; [`config/adguard/bootstrap.txt`](config/adguard/bootstrap.txt)):

```
9.9.9.9
149.112.112.112
2620:fe::fe
2620:fe::9
```

Drop the last two if your network has no IPv6. Then **Test upstreams → Apply**.

Optional: below the list, *Load balancing* (default) uses the fastest upstream; *Parallel requests* asks all of them at once (a bit faster, more traffic).

Source: [Quad9: Service addresses & features](https://quad9.net/service/service-addresses-and-features/).

## Is it really encrypted?

From your computer, ask Quad9 how your query reached it:

```bash
dig @192.168.1.53 +short txt proto.on.quad9.net
```

`"doh"` or `"dot"` = encrypted. `do53-udp` would mean plain DNS; no answer means you're not using Quad9.

## Does it block dangerous sites?

Quad9's official test domain:

```bash
dig @192.168.1.53 isitblocked.org
```

`status: NXDOMAIN` = blocked ("doesn't exist"). No real malware needed. Source: [Quad9 FAQ](https://docs.quad9.net/FAQs/).
