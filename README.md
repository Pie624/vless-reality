# VLESS + REALITY with Xray in Docker

A small, single-user proxy server: Xray-core, VLESS over TCP, `xtls-rprx-vision` flow and REALITY, with access to private networks blocked.

## Field note

The author reports that this setup successfully got past both **state-level censorship** and a **school network firewall**.

The school firewall appeared to be a Palo Alto Networks product: `urlfiltering.paloaltonetworks.com` was blocked, among other signs. The author guesses it was a PA-1410 NGFW. **Neither the vendor nor the model is confirmed.**

This is one person's experience on particular networks at a particular time, not a guarantee. Filtering changes. Using a proxy may break the law where you are or the acceptable-use rules of your school or employer. Check before you use it.

## What you need

- A Linux server with Docker and the Compose plugin
- An address clients can reach, with TCP port 443 open (on a home connection, forward it on your router; this won't work directly behind CGNAT)
- A client that supports VLESS + REALITY, such as v2rayN, v2rayNG, Hiddify, Streisand or Shadowrocket

## Setup

### 1. Get the files

Copy `compose.yaml` and `config.example.json` to the server, then:

```bash
mkdir -p config
cp config.example.json config/config.json
```

### 2. Generate your own values

```bash
IMG=ghcr.io/xtls/xray-core:26.10.31
docker run --rm $IMG uuid        # client ID
docker run --rm $IMG x25519      # private and public key pair
openssl rand -hex 8              # short ID
```

In the `x25519` output, the private key goes on the server. The public key (it may be labelled `Password`) goes in the client.

### 3. Edit `config/config.json`

Replace `YOUR_UUID`, `YOUR_PRIVATE_KEY` and `YOUR_SHORT_ID`.

`target` and `serverNames` use `dl.google.com`. If you change it, pick a site that supports TLS 1.3 and HTTP/2 and is reachable from the network you'll connect from.

The container runs as a non-root user, so `config.json` must be readable by it (mode `644`). To keep other accounts on the server away from it, restrict the project folder: `chmod 700 .`

### 4. Test and start

```bash
docker compose run --rm xray run -test -c /usr/local/etc/xray/config.json
docker compose up -d
docker compose logs -f
```

### 5. Connect a client

Fill in this link and import it:

```
vless://YOUR_UUID@YOUR_SERVER:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=dl.google.com&fp=chrome&pbk=YOUR_PUBLIC_KEY&sid=YOUR_SHORT_ID&type=tcp#reality
```

Treat the filled-in link like a password.

## Blocking private networks

The routing rule sends `geoip:private` to a blackhole, so clients can't reach your router or other devices through the server.

`"domainStrategy": "IPIfNonMatch"` matters. Without it, the rule matched IP addresses but not a hostname that resolves to a private address.

To check, connect through the proxy and open `https://YOUR_ROUTER_IP.nip.io/` (for example `https://192.168.1.1.nip.io/`). It should fail. To see the server's decision, run `docker compose logs --since 1m` and look for `[block]`. Some DNS resolvers refuse to return private addresses, so confirm the name resolves on the server first.

## Logging and maintenance

- The example sets `"access": "none"` so client IPs and destinations aren't recorded. Remove that line temporarily when troubleshooting (you need it removed to see the `[block]` lines above).
- `compose.yaml` caps Docker's log size.
- The image version is pinned. Update it deliberately and re-run the config test.

## Never publish

Your `config/config.json`, private key, UUID, short ID, client link or server address.
