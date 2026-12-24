# Validation matrix: v0.1.0 public beta

This is a **documentation-reviewed beta**, not a claim of a fully verified, production-ready VPN or kill switch. The observations below come from earlier setup and troubleshooting on one Ubuntu cloud VPS and a macOS client, as reported by the operator. They are anonymized summaries, not an independent replay of the final guide. Exact software versions were not consistently recorded for every run. No live network identifiers, personal details, configuration files or raw logs are included.

## Earlier functional observations

| Area | Observation | Evidence status |
|---|---|---|
| Existing Ubuntu VPS and SSH access | The operator established a working server and was able to administer it. The final guide's SSH hardening procedure was not replayed. | Observed in earlier setup |
| Tailscale installation and exit-node selection | The selected Linux exit node carried internet traffic from the macOS client. Both CLI and GUI workflows were used. | Reported functional |
| Public IPv4 routing | Public IPv4 checks matched the intended exit node during successful connected sessions. | Reported functional (sampled only) |
| IPv6 routing | A tunnel route was observed in some sessions, but neither a usable global IPv6 baseline nor full dual-stack leak-prevention evidence was established. | Inconclusive |
| DNS | A browser DNS test returned resolver addresses consistent with the VPS provider. | Reported functional (one test environment) |
| WebRTC | A browser test reported no leak; the public WebRTC address matched the expected exit address. | Reported functional (one browser/session) |
| Stale proxy audit | System-proxy and several application/shell settings were inspected; an obsolete standalone proxy component was removed. | Reported functional (limited scope) |
| Manual disconnect with experimental PF guard | Selected direct IPv4 TCP and UDP DNS probes timed out while the tunnel was stopped. An IPv6 probe did not have a route, which does not prove firewall enforcement. | Limited previous observation; not a universal leak-prevention test |
| Same-boot reconnect | The intended exit node and IPv4 egress returned after a controlled disconnect and reconnect with an experimental guard armed. | Reported functional in that configuration |
| Guard OFF and recovery | Removing the experimental guard restored ordinary connectivity; timed test rollback also restored the prior firewall state. | Reported functional in that configuration |
| Reboot and login | Earlier iterations encountered reconnection problems; a delayed-start revision left ordinary connectivity available until the VPN could be verified and the guard armed. A later boot eventually recovered the intended egress. | Known limitation (boot-time protection not established) |
| One-click controls | A local experimental UI was used to switch deliberately between normal networking and protected-mode requests; status verification was separate. | Prior prototype only (not distributed by this guide) |

These results do **not** validate the full guide on a clean server and do not constitute evidence for leak-free operation. The experimental PF implementation and menu utility are not included in this publication.

## Not yet tested or independently verified

- A fresh Ubuntu deployment following every command in this exact README, including SSH hardening and rollback, provider-specific firewall rules and IPv6 forwarding.
- Fresh independent replication by another operator, or testing on a different cloud provider.
- A genuinely dual-stack network with positive IPv6 connectivity, negative direct IPv6 probes and transition-time packet capture.
- Exit-node key expiry, unexpected daemon crashes, real remote outages, roaming, captive portals and every sleep/wake case.
- Linux desktop, Windows, Android, iOS/iPadOS and all other untested client variants.
- Full cloud decommission and billing-resource cleanup following the final guide.

## Reporting reproducible results

Test on equipment and cloud resources you control, with an independent recovery path. Do not disable protection or interrupt a production VPN merely to test this guide. Use a disposable environment for risky steps.

For any report, record the guide revision, OS/kernel and Tailscale versions, steps performed, expected and actual results, and one of **PASS**, **FAIL**, **NOT TESTED**, or **INCONCLUSIVE**. Remove public/private identifiers, hostnames, logs containing credentials, account information and screenshots that reveal personal data. Generalize results rather than sharing raw configuration. An unsuccessful IPv6 probe without a known working IPv6 baseline is **INCONCLUSIVE**.

A stable release requires an independently reproducible clean installation and documented recovery tests. Community reports can help expand the platform and provider coverage.
