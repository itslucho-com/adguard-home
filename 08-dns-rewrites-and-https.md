# 8. Home names and a padlock: DNS rewrites + HTTPS

## From the `hosts` file to the whole house

In #3, `plex.itslucho.com` only opened on my Mac, because of its `hosts` file. Now AdGuard can answer those names for every device.

*Filters → DNS rewrites → Add DNS rewrite*, one per name ([`config/adguard/rewrites.example.md`](config/adguard/rewrites.example.md)):

| Domain | Answer |
|---|---|
| `pve.itslucho.com` | `192.168.1.10` |
| `plex.itslucho.com` | `192.168.1.50` |
| `adguard.itslucho.com` | `192.168.1.53` |

**No wildcard (`*.itslucho.com`).** My website also lives on `itslucho.com`; a wildcard would send every subdomain (and, depending on the rule, the site itself) to a home IP, and the site would stop opening from my house. One rule per name.

Then clean the `hosts` file on your computer and flush the DNS cache:

```bash
sudo vim /etc/hosts                                   # delete the pve and plex lines
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder   # macOS
```

Test from a phone on the Wi-Fi: `https://plex.itslucho.com` opens.

## AdGuard's own HTTPS (no nginx needed)

Copy the wildcard certificate from #2 to the container (never print the private key on screen):

```bash
scp -P 25953 itslucho-fullchain.pem itslucho.key itslucho@adguard.itslucho.com:~
```

On the container:

```bash
sudo install -d -m 700 /opt/AdGuardHome/ssl
sudo install -m 644 ~/itslucho-fullchain.pem /opt/AdGuardHome/ssl/
sudo install -m 600 ~/itslucho.key /opt/AdGuardHome/ssl/
rm ~/itslucho-fullchain.pem ~/itslucho.key
```

*Settings → Encryption settings*:

| Setting | Value |
|---|---|
| Enable encryption | ✅ |
| Server name | `adguard.itslucho.com` |
| Redirect to HTTPS automatically | ✅ |
| HTTPS port | `443` |
| DNS-over-TLS / DNS-over-QUIC ports | leave them empty if you don't use them (the firewall doesn't open 853 anyway) |
| Certificates | *Set a certificates file path*: `/opt/AdGuardHome/ssl/itslucho-fullchain.pem` |
| Private key | *Set a private key file path*: `/opt/AdGuardHome/ssl/itslucho.key` |

Save, and open `https://adguard.itslucho.com`: padlock, same as Proxmox and Plex.

When you renew the certificate, copy the new files over the same paths and restart AdGuard: `sudo /opt/AdGuardHome/AdGuardHome -s restart`.

Source: [AdGuard Home: Encryption](https://github.com/AdguardTeam/AdGuardHome/wiki/Encryption).

## Locked out of the web UI?

Stop the service, set `enabled: false` in the `tls` section of `/opt/AdGuardHome/AdGuardHome.yaml`, and start it again:

```bash
sudo /opt/AdGuardHome/AdGuardHome -s stop
sudo vim /opt/AdGuardHome/AdGuardHome.yaml
sudo /opt/AdGuardHome/AdGuardHome -s start
```
