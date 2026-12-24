[Русский](README.md) · [Network](docs/network.md) · [Configuration](configs/README.md) · [Troubleshooting](docs/verification.md)

# WireGuard Monitoring · Archive

**February–March 2026** · Diploma project

When a remote host disappears from Grafana, is the VPN down or has Node Exporter stopped responding? In this setup, Prometheus scrapes the client over WireGuard. The server collects tunnel metrics locally, so it can still report the last handshake and traffic counters when the client stops responding.

**Who it’s for** · System administrators and support engineers troubleshooting Linux hosts over a VPN.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/topology-dark.png">
  <img src="assets/topology-light.png" alt="Prometheus on wg-srv scrapes Node Exporter on wg-cli over WireGuard">
</picture>

## Which requests cross the tunnel?

Two VMs shared a Proxmox VE host. The client represented a remote machine. Both VMs brought up `wg0` with [custom systemd units](configs/systemd/README.md).

| Host | OS | wg0 address | Components |
|---|---|---|---|
| wg-srv | ALT Server | 203.0.113.1 | WireGuard, Node Exporter, VPN metrics collector, Prometheus, Grafana |
| wg-cli | ALT Workstation | 203.0.113.2 | WireGuard, Node Exporter |

Prometheus scraped [three targets](configs/prometheus/prometheus.yml.example) every 15 seconds. Two responded locally. Only the request to `203.0.113.2:9100` crossed the tunnel. All three targets were `UP` at the time of the check.

## When client metrics disappear

| Observation on the server | First check |
|---|---|
| Client `DOWN`, recent handshake | Check the client’s local `/metrics` endpoint and TCP port 9100 from the server |
| Client `DOWN`, handshake age keeps rising | Check connectivity over `ens19`, the route through `wg0` and UDP traffic between peers |
| Both exporters `UP`, VPN values frozen | Compare the modification time of `wireguard.prom` with current `wg show` output |

## Comparing peer counters

The server received 180 bytes and sent 92. The client recorded the same counts in reverse. A successful scrape of the client’s Node Exporter also confirmed HTTP connectivity over the VPN.

![Receive and transmit counters on both peers](assets/peer-check.png)

*Recreated terminal output with host aliases and keys removed.*

## Grafana dashboards

Node Exporter Full displayed host resources. A [separate dashboard](monitoring/grafana/README.md) tracked handshake age and traffic rates in both directions. A [server-side script](monitoring/collector/README.md) supplied these metrics through Node Exporter’s textfile collector.

![Handshake age and receive and transmit rates on the server](assets/vpn-trends.png)

*Approximate traces based on the February 9, 2026 dashboard. [Five counter readings](monitoring/grafana/traffic-sample.csv) are available for calculations.*

## Archive contents

The archive includes [configuration examples](configs/README.md), [diagrams](assets/README.md) and [sample metrics](monitoring/collector/wireguard.prom.example). The configurations were reconstructed from project records with placeholders for all keys. They have not been tested in a fresh deployment. The original collector script, its schedule and the dashboard JSON are unavailable. Detailed technical notes are in Russian.
