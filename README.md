# VLESS + REALITY with Xray-core in Docker

A small, self hosted proxy server: Xray-core, VLESS over TCP, `xtls-rprx-vision` flow and REALITY, with access to private networks blocked (for example, if you host it on a machine at home, access to other devices on your home network will be blocked to prevent attackers from breaching your home network).
Only edit if you know what you are doing or using AI tools!!! Editing randomly can result in your home network getting breached by bots on the internet or leaked keys, etc. 

You can connect to your server using my other project called Veil. It is a lightweight proxy client designed to look nice and also not be bloated and heavy with no browser, no Electron, and practically no CPU usage when idle. You can get Veil from here available for Windows only. https://github.com/Pie624/veil/tree/main

## Field note

I have tested in a network using a **Palo Alto Networks** firewall, bypasses perfectly and easily hits **over 600mbps throughput** on a network limited to 700mbps per client. 

This is one person's experience on particular networks at a particular time, not a guarantee. Filtering changes. Using a proxy may break the law where you are or the acceptable-use rules of your school or employer. Check before you use it. This is for educational purposes only, the author does not take ANY responsibilities for your own actions.

## Prerequisites

- A Linux server with Docker and the Compose plugin
- An address clients can reach, with TCP port 443 open (on a home connection, forward it on your router; this won't work directly behind CGNAT)
- For port forwarding, follow this tutorial: https://www.youtube.com/watch?v=jfSLxs40sIw and instead of port 80 use port 443
- A client that supports VLESS + REALITY, such as v2rayN, v2rayNG, Hiddify, Streisand or Shadowrocket, I personally used Streisand on mobile and Veil on PC

## Setup

### 1. Get the files

Copy `compose.yaml` and `config.example.json` to the server, then:

```bash
mkdir -p config
cp config.example.json config/config.json
```

### 2. Generate your own keys IDs (Do NOT share with anyone unless you want them to be able to connect)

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

Treat the filled-in link like a password, also never share this.

To check, connect through the proxy and open `https://YOUR_ROUTER_IP.nip.io/` (for example `https://192.168.1.1.nip.io/`). It should fail. To see the server's decision, run `docker compose logs --since 1m` and look for `[block]`. Some DNS resolvers refuse to return private addresses, so confirm the name resolves on the server first.

## Logging and maintenance

- The example sets `"access": "none"` so client IPs and destinations aren't recorded. Remove that line temporarily when troubleshooting (you need it removed to see the `[block]` lines above).
- `compose.yaml` caps Docker's log size.
- The image version is pinned. Update it deliberately and re-run the config test.

## ANOTHER REMINDER TO NEVER SHOW PEOPLE:

Your `config/config.json`, private key, UUID, short ID, client link or server address.

## Instructions for AI agents

Using an AI agent to set this up or change it? Point it at [AGENTS.md](AGENTS.md) (Claude Code
reads it automatically through `CLAUDE.md`). It tells agents to keep your keys out of git and
out of their output, never weaken the home-network block, test the config before restarting,
and not lock you out of a remote server.


