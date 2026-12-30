# self-host

Kustomize configuration for a self-hosted k3s cluster.

Application services are exposed through Traefik Gateway API resources. The
shared `base/httproute.yml` attaches the normal app route to
`traefik/main-gateway`, and `../base` provides shared LAN/WAN domain values for
Kustomize replacements. Apps add their own `httproute.yml` only for extra routes.

## Private access over Tailscale

The NUC already runs Tailscale. Traefik accepts HTTP on the node's Tailscale
address, so no subnet routes or Funnel are needed. The host service in
`tailscale/dns.service` uses dnsmasq to answer only for `nuc.lan`
and its subdomains. Public `nanova.me` names continue through normal DNS.

For a rebuild, install dnsmasq and sign the host into Tailscale. Check the
unit's domain against `base/.env`, its address against `tailscale ip -4` and
the binary path against `command -v dnsmasq`. Then run from the repo root

```bash
make dns
dig @100.122.2.79 jellyfin.nuc.lan +short
```

`make dns` installs, enables and restarts the service on the local host.
Run it again after editing the unit. It leaves firewall and tailnet settings unchanged.

On this NUC, firewalld assigns unbound interfaces to the default
`FedoraServer` zone. Allow DNS from tailnet clients to the NUC's
Tailscale IP. A local DNS lookup bypasses this inbound firewall check.

```bash
rule='rule family="ipv4" source address="100.64.0.0/10" destination address="100.122.2.79/32" service name="dns" accept'
sudo firewall-cmd --zone=FedoraServer --add-rich-rule="$rule"
sudo firewall-cmd --permanent --zone=FedoraServer --add-rich-rule="$rule"
```

If the NUC's Tailscale IP changes, update the destination in both rules
along with the service and the restricted nameserver. To remove the rules,
repeat both commands with `--remove-rich-rule` in place of `--add-rich-rule`.

In [Tailscale DNS](https://login.tailscale.com/admin/dns), add a custom
nameserver `100.122.2.79` and restrict it to `nuc.lan`. Leave global DNS
unchanged. Clients must accept Tailscale DNS. This overrides LAN resolution
for that suffix while connected. Tailnet access rules must allow trusted
devices to reach TCP/UDP 53 and TCP 80 on the NUC. All apps behind the
shared HTTP listener are reachable through that port.

From a connected device away from home, run
`curl -I http://jellyfin.nuc.lan/` and expect a redirect to the web UI.
To isolate DNS issues, try
`curl -I --resolve jellyfin.nuc.lan:80:100.122.2.79 http://jellyfin.nuc.lan/`.
To roll back, remove the restricted nameserver in Tailscale first, then
run `sudo systemctl disable --now dns.service` on the NUC.
