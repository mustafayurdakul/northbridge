# Northbridge Control Trial

This stack runs a small self-hosted control server behind Caddy. It is intended
for a controlled test of whether a self-hosted coordination server works on the
network where the default Tailscale control plane is blocked.

Do this only where your organization approves running an overlay VPN.

## Network Requirements

The host running this stack needs:

- Public DNS for `NORTHBRIDGE_CONTROL_HOST`.
- Inbound TCP `80` and `443` for Caddy and ACME certificates.
- Inbound UDP `3478` for the embedded DERP/STUN path.
- Zscaler policy that allows `https://NORTHBRIDGE_CONTROL_HOST` without TLS inspection.

Direct peer traffic still depends on client network policy. If Zscaler blocks
direct UDP, clients may only work through the embedded DERP relay.

## Configure

Copy the templates:

```bash
cp .env.example .env
cp config/config.yaml.example config/config.yaml
```

Edit `.env`:

```text
NORTHBRIDGE_CONTROL_HOST=control.yourdomain.example
```

Edit `config/config.yaml` and replace both placeholders:

```yaml
server_url: https://control.yourdomain.example
dns:
  base_domain: tailnet.yourdomain.example
```

`server_url` must exactly match the URL clients use with `--login-server`.
`dns.base_domain` must be different from the control server hostname.

## Start

```bash
docker compose config
docker compose up -d
docker compose logs -f northbridge-control
```

Verify the public health endpoint:

```bash
curl -fsSL https://control.yourdomain.example/health
```

## Create a Test User and Key

Create the control-plane user that owns the Northbridge exit node:

```bash
docker compose exec northbridge-control /ko-app/northbridge-control --config /etc/northbridge-control/config.yaml users create northbridge
docker compose exec northbridge-control /ko-app/northbridge-control --config /etc/northbridge-control/config.yaml users list
```

Create a reusable preauth key for the exit-node container:

```bash
docker compose exec northbridge-control /ko-app/northbridge-control --config /etc/northbridge-control/config.yaml preauthkeys create --user <USER_ID> --reusable --expiration 8760h
```

Put that key in the root `.env` as `TS_AUTHKEY`.

## Join the Northbridge Container

From the repository root, set these values in `.env`:

```text
TS_AUTHKEY=<northbridge-control-preauth-key>
NORTHBRIDGE_CONTROL_URL=https://control.yourdomain.example
TS_EXTRA_ARGS=--advertise-exit-node
```

Then start Northbridge against the self-hosted control server:

```bash
docker compose -f compose.yml -f compose.northbridge-control-client.yml up -d
docker compose exec northbridge tailscale status
```

The control-server client override stores state in `northbridge-control-state/` at
the repository root. Approve the exit-node route after Northbridge appears. Run
these commands on the control-server host, from this `northbridge-control/`
directory:

```bash
docker compose exec northbridge-control /ko-app/northbridge-control --config /etc/northbridge-control/config.yaml nodes list-routes
docker compose exec northbridge-control /ko-app/northbridge-control --config /etc/northbridge-control/config.yaml nodes approve-routes --identifier <NODE_ID> --routes 0.0.0.0/0
```

## Client Test

Create a short-lived key on the control-server host, from this
`northbridge-control/` directory:

```bash
docker compose exec northbridge-control /ko-app/northbridge-control --config /etc/northbridge-control/config.yaml users create test
docker compose exec northbridge-control /ko-app/northbridge-control --config /etc/northbridge-control/config.yaml users list
docker compose exec northbridge-control /ko-app/northbridge-control --config /etc/northbridge-control/config.yaml preauthkeys create --user <USER_ID> --expiration 24h
```

On a test client:

```bash
tailscale up --login-server https://control.yourdomain.example --authkey <CLIENT_AUTH_KEY>
tailscale netcheck
tailscale set --exit-node=northbridge
```

If `netcheck` shows UDP blocked, expect relayed performance. If the login fails
with TLS or WebSocket errors, Zscaler is still intercepting or blocking the
control-server hostname.
