# Northbridge for Windows via Docker

This runs an exit node in Docker on a Windows machine that already has a secure
web/VPN client connected. Other devices in your private network can then choose
this node as their exit node.

Important limitation: Docker Desktop on Windows runs Linux containers through a
small Linux VM and forwards outbound container traffic through Docker Desktop's
Windows backend process. This setup only shares the secure egress path if your
company policy allows Docker Desktop/container traffic through that client.

Only use this where your organization permits sharing the secure connection.

This setup is not a kill switch. If the secure web/VPN client disconnects and
Windows still allows Docker Desktop traffic to reach the internet, client
traffic using this exit node might fall back to the normal network path. If you
need a hard guarantee, enforce that at the Windows endpoint/security-client
policy layer for Docker Desktop's backend process.

## Files

- `Dockerfile`: wraps the upstream client image with a neutral local image name.
- `compose.yml`: default Windows-friendly userspace exit-node setup.
- `compose.kernel.yml`: optional kernel-mode override for better performance and
  fuller protocol support.
- `compose.northbridge-control-client.yml`: optional client override for the
  self-hosted Northbridge Control trial.
- `northbridge-control/`: optional self-hosted control-server trial stack.
- `.env.example`: copy to `.env` and add your auth key.

## Start on Windows

Run these commands from PowerShell in this directory.

```powershell
copy .env.example .env
notepad .env
docker compose config
docker compose up -d
docker compose logs -f northbridge
```

In `.env`, replace `TS_AUTHKEY` with a real auth key from:

```text
https://login.tailscale.com/admin/settings/keys
```

Use a non-ephemeral key. A one-off key is fine because `./northbridge-state` keeps
the node identity after the first login.

## Approve the Exit Node

1. Open the Machines page:

   ```text
   https://login.tailscale.com/admin/machines
   ```

2. Find `northbridge`, or whatever you set in `TS_HOSTNAME`.
3. Open its route settings.
4. Enable `Use as exit node`.
5. Disable key expiry for this machine if you want it to run continuously.

The provider requires the node to advertise itself as an exit node and then be
allowed by an Owner, Admin, or Network admin.

## Use the Exit Node from Another Device

On another device, choose `northbridge` as the exit node from the client UI.

From a CLI client:

```bash
tailscale set --exit-node=northbridge
```

If you still need local LAN access on the client while using the exit node:

```bash
tailscale set --exit-node=northbridge --exit-node-allow-lan-access=true
```

Do not select this Docker exit node from the same Windows machine that is
running Docker and the secure web/VPN client. That host already has the secure
connection, and using its own container as an exit node can create confusing
routing behavior.

## Verify Secure Egress Is Actually Being Used

First check the public IP from the Windows host:

```powershell
(Invoke-WebRequest -UseBasicParsing https://ifconfig.me/ip).Content.Trim()
```

Then check Docker Desktop/container egress:

```powershell
docker run --rm curlimages/curl:latest -fsSL https://ifconfig.me/ip
```

If those addresses match the secure egress address, Docker traffic is going
through the same path.

Run this check after the secure web/VPN client connects. If the client
reconnects or changes policy, restart the container and verify again:

```powershell
docker compose restart northbridge
```

After another device selects `northbridge`, check that device's public IP:

```bash
curl -fsSL https://ifconfig.me/ip
```

It should show the same secure egress address. If it shows your normal ISP
address, the secure web/VPN client is not capturing Docker Desktop traffic.

## Optional Kernel Mode

The default `compose.yml` uses userspace networking because it works
better with Docker Desktop restrictions. Userspace mode is usually enough for
web, DNS, and normal TCP/UDP traffic. It is Layer 4 routing: TCP and UDP are
relayed, ping is reconstructed, and other IP protocols are not supported.

For better performance and more complete protocol handling, try kernel mode:

```powershell
docker compose down
docker compose -f compose.yml -f compose.kernel.yml up -d
```

Kernel mode needs `/dev/net/tun`, `NET_ADMIN`, `NET_RAW`, and IP forwarding
inside the Docker Linux VM. If Docker Desktop or your endpoint policy blocks
those permissions, use the default userspace mode instead.

## Optional Northbridge Control Trial

This repo includes a trial self-hosted coordination server stack in
`northbridge-control/` plus a client override for this container. The override
stores client state in `northbridge-control-state/` so
it does not replace the default `northbridge-state/` registration.

Use this only with organizational approval. It does not bypass Zscaler if policy
blocks overlay VPN behavior, TLS-inspects the control-server hostname, or blocks
the required UDP traffic.

1. Deploy the public control-server stack from `northbridge-control/README.md`.
2. Create a control-server preauth key.
3. In the root `.env`, set:

   ```text
   TS_AUTHKEY=<northbridge-control-preauth-key>
   NORTHBRIDGE_CONTROL_URL=https://control.yourdomain.example
   TS_EXTRA_ARGS=--advertise-exit-node
   ```

4. Start Northbridge against the self-hosted control server:

   ```powershell
   docker compose -f compose.yml -f compose.northbridge-control-client.yml up -d
   docker compose exec northbridge tailscale status
   ```

5. On the control-server host, from the `northbridge-control/` directory,
   approve the exit-node route:

   ```bash
   docker compose exec northbridge-control /ko-app/northbridge-control --config /etc/northbridge-control/config.yaml nodes list-routes
   docker compose exec northbridge-control /ko-app/northbridge-control --config /etc/northbridge-control/config.yaml nodes approve-routes --identifier <NODE_ID> --routes 0.0.0.0/0
   ```

## Useful Commands

```powershell
docker compose ps
docker compose logs -f northbridge
docker compose exec northbridge tailscale status
docker compose exec northbridge tailscale ip -4
docker compose down
```

To reset and register a fresh node:

```powershell
docker compose down
Remove-Item -Recurse -Force .\northbridge-state
docker compose up -d
```

You may also want to delete the old machine entry from the admin console.

## Troubleshooting

If the node appears in the admin console but is not available as an exit node,
approve `Use as exit node` in the Machines page.

If clients cannot reach the internet through the exit node, check whether Docker
egress uses the secure web/VPN client with the `curlimages/curl` command above.

If kernel mode fails to start, return to userspace mode:

```powershell
docker compose down
docker compose up -d
```

If your private-network ACLs are customized, make sure users are allowed to use exit
nodes through `autogroup:internet`.

## References

- Docker image parameters: https://tailscale.com/docs/features/containers/docker/docker-params
- Exit nodes: https://tailscale.com/docs/features/exit-nodes
- Kernel vs userspace routing: https://tailscale.com/docs/reference/kernel-vs-userspace-routers
- Docker Desktop networking: https://docs.docker.com/desktop/features/networking/
