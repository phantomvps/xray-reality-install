# xray-reality-install

One readable script that turns a fresh Ubuntu or Debian server into an [Xray](https://github.com/XTLS/Xray-core) **VLESS + REALITY** server and prints a client link.

```bash
curl -fsSLO https://raw.githubusercontent.com/phantomvps/xray-reality-install/main/xray-reality.sh
less xray-reality.sh                                   # read it first
sudo REALITY_SNI=www.example.com bash xray-reality.sh  # install and print the client link
sudo bash xray-reality.sh show                         # print the link again
```

`REALITY_SNI` is a public HTTPS site with TLS 1.3 and HTTP/2 that does not redirect to another domain. The script checks that before it changes anything.

## What it does

- Installs Xray with the official XTLS installer and checks the SHA-256 of the release it downloads.
- Writes `/usr/local/etc/xray/config.json`: VLESS, flow `xtls-rprx-vision`, REALITY on TCP 443, traffic to private networks blocked. It tests the config before it restarts Xray.
- Saves the client details in `/root/xray-reality-client.txt` and shows a link and a QR code.
- Opens the port in `ufw` only if `ufw` is already active. It does not touch SSH.
- No telemetry. Network use: apt mirrors, github.com (installer and Xray release) and one TLS check to `REALITY_SNI`.

Settings (environment variables): `REALITY_SNI` (required), `XRAY_PORT` (443), `XRAY_HOST` (only behind NAT).

Undo: `bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ remove --purge` and `rm /root/xray-reality-client.txt`.

## Clients

Use any client app that supports VLESS with REALITY and `xtls-rprx-vision`. Paste the link the script prints, or scan the QR code. REALITY can help on networks that filter VPN protocols; nobody can promise it works everywhere.

## Status

Tested on fresh Ubuntu 24.04 and Debian 12 servers (9 December 2026): install, a real client through the server, a second run and a reboot. Use it on a fresh server and read it before you run it.

## Docs

- Guide: [Xray REALITY in one command](https://phantomvps.com/blog/xray-reality-one-command-install?ref=github)
- Manual version of the same setup: [Xray VLESS + REALITY on a VPS](https://phantomvps.com/blog/xray-vless-reality-on-a-vps?ref=github)
- One-click app form with install, verify and uninstall actions: [ready apps](https://phantomvps.com/ready-apps?ref=github), [`ready-apps/xray-reality.sh`](https://github.com/phantomvps/server-install-scripts/tree/main/ready-apps)
- More scripts: [server-install-scripts](https://github.com/phantomvps/server-install-scripts)

Made by the [PhantomVPS](https://phantomvps.com/?ref=github) team. Works with any provider. Use it lawfully. MIT license.

## Docs and mirrors

- Docs: [Xray REALITY ready app docs](https://phantomvps.com/docs/app-xray-reality?ref=github)
- Primary repository: [GitHub](https://github.com/phantomvps/xray-reality-install). Read-only mirror: [GitLab](https://gitlab.com/phantomvps/xray-reality-install), synced daily. Please open issues and pull requests on GitHub.
