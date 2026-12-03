# 4. Install AdGuard Home

## Port 53 must be free

Before installing, check that nothing else is listening on port 53 inside the container:

```bash
sudo ss -tulpn | grep ':53 '
```

No output is good. If `systemd-resolved` shows up, turn off its stub listener (don't make the container privileged for this):

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d
printf '[Resolve]\nDNSStubListener=no\n' | sudo tee /etc/systemd/resolved.conf.d/adguardhome.conf
sudo systemctl restart systemd-resolved
```

Source: [AdGuard Home issue #1289](https://github.com/AdguardTeam/AdGuardHome/issues/1289).

## The official script: read it before you run it

It's a script from the internet, so download it first, read it, and only then run it:

```bash
sudo apt install -y curl
curl -s -S -L https://raw.githubusercontent.com/AdguardTeam/AdGuardHome/master/scripts/install.sh -o install.sh
less install.sh
sudo sh install.sh -v
```

It downloads the latest release, installs it in `/opt/AdGuardHome` and registers it as a service, so it starts on its own with the container. Other options: `-c` (channel), `-r` (reinstall), `-u` (uninstall). Source: [AdGuard Home README](https://github.com/AdguardTeam/AdGuardHome#automated-install-linux-and-mac).

> **Always the latest version.** v0.107.73 fixed a vulnerability that allowed skipping authentication. To update later: the *Update now* button in the web UI, or `sudo /opt/AdGuardHome/AdGuardHome --update`.

Service commands:

```bash
sudo /opt/AdGuardHome/AdGuardHome -s status     # also: start | stop | restart
```

## The setup wizard, through an SSH tunnel

The wizard runs **only the first time**, on port `3000`. Instead of opening that port in the firewall, send it through the SSH you already have. On your computer:

```bash
ssh -p 25953 -L 3000:127.0.0.1:3000 itslucho@192.168.1.53
```

Leave that session open and browse to `http://localhost:3000`. The wizard asks three things:

| Wizard step | Value |
|---|---|
| Admin web interface | All interfaces · port `80` |
| DNS server | All interfaces · port `53` |
| Authentication | your user + a long password |

When it finishes, AdGuard moves its web UI to port 80 and **port 3000 stops being used**. Check it and close the tunnel:

```bash
sudo ss -tlnp | grep 3000      # no output
exit                           # closes the tunnel
```

Now open `http://192.168.1.53`. The dashboard shows **0 DNS queries**: nobody is asking it anything yet. That changes in step 7.

Source for ports: [AdGuard Home: Getting started](https://adguard-dns.io/kb/adguard-home/getting-started/).
