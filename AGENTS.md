# Instructions for AI agents

This file is for AI agents (Claude Code, Codex, Cursor, Copilot and similar) that edit this repo
or help someone set up and run the server it describes. Humans may find it useful too.

## What this is

A self-hosted proxy server: [Xray-core](https://github.com/XTLS/Xray-core) in Docker, VLESS over
TCP with the `xtls-rprx-vision` flow and REALITY, with access to private networks blocked.

| File | What |
| --- | --- |
| `compose.yaml` | One `xray` service; the image version is pinned; host port 443 -> container 8443; `./config` mounted read-only; Docker log size capped |
| `config.example.json` | Template server config with `YOUR_UUID`, `YOUR_PRIVATE_KEY`, `YOUR_SHORT_ID` placeholders |
| `README.md` | Setup guide in the owner's own voice |
| `.gitignore` | Keeps `config/`, backups (`*.bak*`), `*.key` and `.env` out of git |

The real config lives in `config/config.json` on the server and is never committed.

The companion Windows client is [Veil](https://github.com/Pie624/veil), which imports the
`vless://` link from step 5 of the README.

## Ground rules

1. **Never commit or print secrets.** The UUID, REALITY private key, short ID, a filled-in
   `vless://` link and the server's public address are credentials. Keep placeholders in this
   repo. When reading a live `config/config.json`, mask those values before showing output, and
   don't paste them into issues, pull requests, commit messages or logs.
2. **Keep the private-network block.** The routing rule `geoip:private -> block`, together with
   `"domainStrategy": "IPIfNonMatch"` (which also blocks hostnames that resolve to private
   addresses, e.g. `192.168.1.1.nip.io`), stops anyone using the proxy from reaching the
   owner's home network. Don't remove, weaken or work around it unless the owner explicitly asks.
   Narrow exceptions are possible but are the owner's call.
3. **Keep logging private by default.** `"access": "none"` means client IPs and destinations
   aren't recorded. Only remove it temporarily for troubleshooting, and put it back.
4. **Test before you restart.** After any config change:
   `docker compose run --rm xray run -test -c /usr/local/etc/xray/config.json`, then
   `docker compose up -d`, then check `docker compose logs --since 1m`.
5. **Back up before editing a live config**, e.g. `cp config/config.json config/config.json.bak-YYYYMMDD`
   (`*.bak*` is ignored by git).
6. **Don't lock the owner out.** The server is often a home machine reached remotely. Don't
   change SSH, firewall rules, port forwarding or the published port without being asked, and
   avoid steps that could leave the box unreachable. Only TCP 443 needs to be exposed.
7. **Generate fresh keys** for every deployment (`xray uuid`, `xray x25519`, `openssl rand -hex 8`).
   Never reuse keys from examples, other people, or earlier conversations. In newer Xray
   versions the `x25519` output labels the public key `Password`.

## Changing things

- **Upgrading Xray:** change the image tag in `compose.yaml` *and* the `IMG=` line in the
  README, read the Xray release notes for config changes, and run the config test (rule 4).
- **Changing the REALITY target:** `target` and `serverNames` must match. Pick a site that
  supports TLS 1.3 and HTTP/2 and is reachable from the client's network; update the README's
  example link (`sni=`) too.
- **Editing the README:** it's written in the owner's voice. Fix facts and commands; keep the
  tone, the field note and the warnings.
- **Commits:** use the GitHub no-reply address (`<id>+<user>@users.noreply.github.com`), never a
  personal email.

## Checking a deployment

- Config test passes (rule 4) and `docker compose ps` shows the container running.
- A client connects with the filled-in link (README step 5).
- Through the proxy, `https://<router-ip>.nip.io/` must fail, and with access logging
  temporarily on, `docker compose logs --since 1m` shows `[block]` for it.
- Only port 443 is reachable from outside.
