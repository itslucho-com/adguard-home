# 11. What skips DNS filtering (extra, not in the video)

A DNS filter only sees the queries that reach it. Things that go around it:

- **Browsers with their own encrypted DNS** (Secure DNS / DNS-over-HTTPS turned on in Chrome, Firefox, Edge…): they ask their own provider. Turn it off, or set it to "use the system's DNS".
- **iCloud Private Relay** (iPhone, iPad, Mac): Safari resolves through Apple. AdGuard can ask Apple devices to turn it off on your network by answering NXDOMAIN to `mask.icloud.com` and `mask-h2.icloud.com` (a custom rule: `||mask.icloud.com^` and `||mask-h2.icloud.com^`). Apple shows a notice on the device. ([Apple](https://developer.apple.com/support/prepare-your-network-for-icloud-private-relay/))
- **Devices with a hardcoded DNS** (some TVs and IoT devices use 8.8.8.8 directly). Fixing it needs router rules that redirect or block outbound DNS.
- **VPNs:** traffic inside the VPN uses the VPN's DNS.
- **IPv6** when the router keeps announcing its own DNS: see [step 7](07-router-dhcp-ipv6.md).
