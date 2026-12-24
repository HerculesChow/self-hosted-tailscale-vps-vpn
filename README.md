![Build your own VPS VPN with Tailscale](assets/hero-banner.svg)

# Build your own VPS VPN with Tailscale

A practical, provider-neutral guide to provisioning a Linux cloud server, routing your devices through it as a Tailscale exit node, checking for IP and DNS leaks, and recovering safely when something breaks.

| Field | Status |
|---|---|
| Target server OS | Ubuntu 22.04 LTS and Ubuntu 24.04 LTS |
| Target clients | macOS, Linux, Windows, Android, iOS |
| Documentation review | Reviewed against official Tailscale, OpenSSH, Ubuntu, and cloud documentation |
| Release status | v0.1.0 public beta (clean replay of the final guide pending) |
| Prior functional evidence | Reported observations from an earlier Ubuntu VPS + macOS setup; see the [anonymized validation matrix](docs/test-matrix.md) |
| Other platforms | Ubuntu 22.04 LTS, Linux clients, Windows, Android, and iOS/iPadOS: documentation-reviewed; not independently live-tested |

> [!NOTE]
> This beta guide has been reviewed against official documentation, but the final sequence has not been independently replayed from a clean VPS. Prior functional tests are not a security certification. This guide is educational and does not guarantee anonymity, uninterrupted uptime, or leak-free operation. Check the linked official documentation for your exact OS and cloud provider before changing SSH or firewall settings. Never apply unfamiliar firewall rules to a server or laptop you cannot recover locally.

## Contents

1. [Quick start](#1-quick-start)
2. [What you will build](#2-what-you-will-build)
3. [Choose a VPS and understand costs](#3-choose-a-vps-and-understand-costs)
4. [Create an SSH key and provision the server](#4-create-an-ssh-key-and-provision-the-server)
5. [Secure and update your Linux VPS](#5-secure-and-update-your-linux-vps)
6. [Install Tailscale and advertise an exit node](#6-install-tailscale-and-advertise-an-exit-node)
7. [Connect your devices](#7-connect-your-devices)
8. [Verify the route, IPv4, IPv6, and DNS](#8-verify-the-route-ipv4-ipv6-and-dns)
9. [Check browsers and stale proxies](#9-check-browsers-and-stale-proxies)
10. [Reconnect automatically without false confidence](#10-reconnect-automatically-without-false-confidence)
11. [Understand kill switches and safe failure](#11-understand-kill-switches-and-safe-failure)
12. [Test failure and recovery](#12-test-failure-and-recovery)
13. [Optional one-click controls](#13-optional-one-click-controls)
14. [Performance and troubleshooting](#14-performance-and-troubleshooting)
15. [Maintenance schedule and cost control](#15-maintenance-schedule-and-cost-control)
16. [Rollback and decommission](#16-rollback-and-decommission)
17. [Security checklist](#17-security-checklist)
18. [Platform appendices](#18-platform-appendices)
19. [FAQ](#19-faq)
20. [Glossary](#20-glossary)
21. [References](#21-references)

## 1. Quick start

If you already know how to provision a Linux VM and use SSH, follow this condensed path. Each step links to the full instructions and safety checks below.

1. Choose an Ubuntu LTS VPS in a region near you and set up a billing alert ([Section 3](#3-choose-a-vps-and-understand-costs)).
2. Generate a dedicated `ed25519` SSH key on your local computer (using Bash on macOS/Linux or PowerShell on Windows) and paste only the `.pub` key into your cloud provider ([Section 4](#4-create-an-ssh-key-and-provision-the-server)).
3. Restrict inbound cloud firewall rules to SSH (TCP 22) from your admin IP and, optionally, Tailscale UDP 41641 ([Section 4.2](#42-configure-initial-cloud-network-access)).
4. Log in over SSH, update packages, inspect the existing host firewall, harden SSH with a first-loaded drop-in and verify effective values with `sshd -T`, then record the VPS's public IPv4/IPv6 egress ([Section 5](#5-secure-and-update-your-linux-vps)).
5. Install Tailscale from official sources, enable IPv4/IPv6 forwarding (with `accept_ra = 2` if your VPS uses SLAAC IPv6), and optionally tune UDP GRO forwarding if your NIC supports it ([Section 6.1](#61-install-the-official-client-on-the-vps) and [Section 6.2](#62-enable-forwarding-safely)).
6. Run `sudo tailscale set --advertise-exit-node`, approve the exit node in the Tailscale admin console, and decide on key expiry ([Section 6.3](#63-advertise-approve-and-manage-key-expiry)).
7. Install the official Tailscale client on your devices and select your VPS as the exit node ([Section 7](#7-connect-your-devices)).
8. Verify public IPv4, IPv6, routing tables, DNS resolvers, and WebRTC behavior ([Section 8](#8-verify-the-route-ipv4-ipv6-and-dns) and [Section 9](#9-check-browsers-and-stale-proxies)).
9. Configure automatic reconnection if desired and review your platform's documented vs. unverified fail-closed limits ([Section 10](#10-reconnect-automatically-without-false-confidence) and [Section 11](#11-understand-kill-switches-and-safe-failure)).
10. Test disconnecting, reconnecting, and rolling back before relying on the setup ([Section 12](#12-test-failure-and-recovery) and [Section 16](#16-rollback-and-decommission)).

## 2. What you will build

A virtual private server (VPS) is a rented Linux virtual machine running in a cloud data center. This guide configures a VPS as a private Tailscale exit node for your own devices.

![System architecture: data plane and control plane](assets/architecture-pixel.svg)

By default, Tailscale builds a private mesh network (a tailnet) between your devices while sending regular internet traffic through your local network. When you select an exit node, eligible public internet traffic travels through the encrypted tunnel to the VPS and leaves from the VPS's public IP address. This differs from a subnet router (which exposes a private LAN) and from an application-level SOCKS or HTTP proxy (which only covers apps configured to use it).

### Advantages

- You control the server, operating system, region, and updates.
- You can share the same exit node across your laptops, desktops, and phones without configuring per-app proxies.
- The VPS does not expose a public proxy port; only authenticated peers authorized by your tailnet policy can use it.
- You can switch back to your ordinary internet connection whenever you want.

### Limitations to accept upfront

| Limitation | What it means in practice |
|---|---|
| Data-center IP address | Cloud VPS addresses belong to hosting providers rather than residential ISPs. Some websites, streaming services, and banks block or challenge data-center IPs. |
| Single-user correlation | Unlike a shared commercial VPN pool where thousands of customers share one IP address, traffic from a dedicated VPS IP may be easier to correlate with your server or cloud account. |
| No anonymity guarantee | Websites still see cookies, logged-in accounts, browser fingerprints, and data you submit. Your VPS provider can see unencrypted metadata and traffic leaving the VPS. Keep using HTTPS everywhere. |
| Geolocation varies | IP geolocation databases frequently disagree. A server's public IP country does not prove your physical location or grant access to restricted services. |
| Legal and policy compliance | Follow applicable laws, cloud provider acceptable-use policies, and your employer's or school's network rules. |
| Auto-connect is not a kill switch | Disconnecting Tailscale or rebooting your device can send traffic over your ordinary connection unless an operating-system kill switch blocks it. |
| Free tiers change | Cloud free capacity, bandwidth allowances, IP addresses, and Tailscale plan limits can change without notice. |

### Prerequisites

- A cloud account and an Ubuntu 22.04 LTS or 24.04 LTS VPS (other supported Linux distributions work with adapted commands).
- A local computer with an SSH client and administrator privileges on your own devices.
- A Tailscale account with permission to approve exit nodes.
- Multi-factor authentication (MFA) enabled on both your cloud account and your Tailscale identity provider.
- Access to your cloud provider's web or serial console for emergency recovery.

Every code block names the machine where you should run it (`Local computer (macOS / Linux)`, `Local computer (Windows PowerShell)`, `Linux VPS`, `Mac Terminal`, or `Linux client`). Shell prompts are omitted so you can copy commands cleanly. Example addresses such as `203.0.113.10` and `198.51.100.24` are RFC 5737 documentation placeholders and will not work on the public internet. Replace them with your own values, and never share private keys, auth URLs, API tokens, or raw logs.

## 3. Choose a VPS and understand costs

A small VM with 1 to 2 vCPUs and 1 GB of RAM is enough for personal browsing, calls, and everyday streaming. Real throughput depends on CPU performance, WireGuard encryption overhead, distance to the region, direct vs. relayed routing, and provider network caps. Both x86-64 and ARM64 (such as OCI Ampere A1) work well with Ubuntu LTS and Tailscale.

### Provider comparison

Pricing, IPv6 availability, and free allowances change regularly. Verify current terms in each provider's official documentation before launching a VM.

| Provider | Billing model | IPv6 and guest firewall notes | Official documentation |
|---|---|---|---|
| Oracle Cloud (OCI) Always Free | Free-tier shapes available in home region; capacity can be scarce; set a soft Budget alert | Optional VCN IPv6; Ubuntu images ship with strict `iptables` rules (avoid UFW) | [OCI Always Free](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm), [OCI Budgets](https://docs.oracle.com/en-us/iaas/Content/Billing/Concepts/budgetsoverview.htm) |
| Hetzner Cloud | Low-cost hourly/monthly paid VMs; large included traffic pool; IPv4 may be billed separately on some plans | IPv6 included; minimal guest firewall plus cloud firewalls | [Hetzner Cloud Firewalls](https://docs.hetzner.com/cloud/firewalls/overview/) |
| DigitalOcean | Predictable monthly/hourly paid droplets with pooled outbound transfer | Free opt-in IPv6; standard Ubuntu UFW and free cloud firewalls | [DigitalOcean Cloud Firewalls](https://docs.digitalocean.com/products/networking/firewalls/) |
| Vultr | Predictable monthly/hourly paid VMs; check regional bandwidth allowances | Free opt-in IPv6; standard Ubuntu UFW and cloud firewall groups | [Vultr Firewall Groups](https://docs.vultr.com/products/network/firewall-groups) |
| Linode (Akamai Cloud) | Predictable monthly/hourly paid VMs with pooled outbound transfer | Free IPv6; standard Ubuntu UFW and free cloud firewalls | [Akamai Cloud Firewalls](https://techdocs.akamai.com/cloud-computing/docs/getting-started-with-cloud-firewalls) |

### What to check before creating any VM

| Area | Check before launching |
|---|---|
| Region | Latency from your physical location, stock availability, and local restrictions. |
| Compute | vCPU, RAM, architecture (ARM64 vs. x86-64), and network bandwidth limits. |
| Storage | Boot volume size, snapshots, backups, and separately billed block volumes. |
| Public networking | Public IPv4 availability, whether stopping the VM releases the IP, and IPv6 support. |
| Egress | Monthly outbound transfer allowance and overage billing rules. |
| Firewalls | Cloud security lists/groups and the Linux guest firewall are separate layers. |
| Account safety | MFA enabled, recovery codes stored offline, and billing alerts configured. |

<details>
<summary><strong>Walkthrough example: Oracle Cloud Infrastructure (OCI)</strong></summary>

OCI is one option, not a requirement. Review Oracle's [Always Free resources documentation](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm) before launching anything. Free eligibility depends on your home region, shape, boot disk size, and total allocated resources across compartments.

1. Open the OCI Console and select your home region and target compartment.
2. Go to **Compute > Instances > Create instance** (see [Creating an instance](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/launchinginstance.htm)).
3. Name the instance something generic, such as `personal-exit-node`.
4. Choose an Ubuntu LTS image (22.04 or 24.04) and an eligible shape. Check the estimated monthly cost before clicking create.
5. Select a Virtual Cloud Network (VCN) and public subnet with an Internet Gateway route, and assign a public IPv4 address. (A private subnet with a NAT Gateway and Bastion works too, but requires a separate SSH bootstrap path and may incur NAT Gateway charges.)
6. Paste only your SSH **public** key from [Section 4.1](#41-create-an-ssh-key-on-your-local-computer).
7. Keep the boot volume within your intended size and avoid optional paid backups or add-ons unless you want them.
8. Confirm the cost estimate, create the instance, and wait for its state to reach **Running**.
9. Note the default username (`ubuntu` for Ubuntu images) and the public IPv4 address privately.
10. Create a billing alert under **Billing & Cost Management > Budgets** (see [OCI Budgets](https://docs.oracle.com/en-us/iaas/Content/Billing/Concepts/budgetsoverview.htm)). Budgets send notifications; they do not automatically shut down billable resources.

</details>

## 4. Create an SSH key and provision the server

### 4.1 Create an SSH key on your local computer

Create a dedicated key pair for this VPS. Always check that you are not about to overwrite an existing key.

**Local computer (macOS / Linux):**
```bash
ls -l ~/.ssh/vps-vpn-ed25519 ~/.ssh/vps-vpn-ed25519.pub 2>/dev/null
```

If neither file exists, generate an `ed25519` key with a strong passphrase:

**Local computer (macOS / Linux):**
```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/vps-vpn-ed25519 -C "vps-vpn"
chmod 600 ~/.ssh/vps-vpn-ed25519
cat ~/.ssh/vps-vpn-ed25519.pub
```

<details>
<summary><strong>Windows PowerShell (built-in OpenSSH)</strong></summary>

Check whether the key already exists:

```powershell
Test-Path "$HOME\.ssh\vps-vpn-ed25519", "$HOME\.ssh\vps-vpn-ed25519.pub"
```

If both return `False`, create the directory (if needed), generate the key with a strong passphrase, verify the private key ACL belongs only to your user, and print the public key:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.ssh" | Out-Null
ssh-keygen -t ed25519 -f "$HOME\.ssh\vps-vpn-ed25519" -C "vps-vpn"
icacls "$HOME\.ssh\vps-vpn-ed25519"
Get-Content "$HOME\.ssh\vps-vpn-ed25519.pub"
```

</details>

Paste the `.pub` output into your cloud provider's SSH public key field. The file without `.pub` is your private key; never upload it, paste it into chat, or commit it to Git.

### 4.2 Configure initial cloud network access

Configure your cloud provider's firewall (Security List, Network Security Group, or Cloud Firewall) to allow only required inbound traffic:

| Protocol | Port | Source | Purpose |
|---|---:|---|---|
| TCP | 22 | Your admin IPv4/32 (example: `198.51.100.24/32`) | Initial SSH administration |
| UDP | 41641 | Optional: known peer IPs or `0.0.0.0/0` | Improves direct WireGuard connections; optional because Tailscale can traverse NAT or use DERP relays |

All other inbound traffic should be denied unless you deliberately run another service. If you enable IPv6, configure IPv6 ingress rules separately. Outbound traffic should remain allowed so the VPS can reach package repositories, Tailscale coordination servers (TCP 443), STUN (UDP 3478), and public internet destinations.

Never expose SOCKS, HTTP proxy, database, or admin dashboard ports to the public internet. See [Tailscale firewall ports](https://tailscale.com/docs/reference/faq/firewall-ports). Because your home or mobile IP can change, keep your provider's web console accessible so you can update the SSH source rule if needed.

### 4.3 First SSH login

Replace `203.0.113.10` with your VPS public IPv4 address and use your image's documented username (`ubuntu` on Ubuntu cloud images):

**Local computer (macOS / Linux):**
```bash
ssh -i ~/.ssh/vps-vpn-ed25519 ubuntu@203.0.113.10
```

**Local computer (Windows PowerShell):**
```powershell
ssh -i "$HOME\.ssh\vps-vpn-ed25519" ubuntu@203.0.113.10
```

Verify the server's SSH host key fingerprint against your cloud provider's console log before typing `yes`. If you ever see a host-key mismatch warning on an existing server without having rebuilt it, stop and investigate before connecting.

If SSH times out or refuses the connection, verify the VM is running, check the public IP, confirm the cloud firewall and route table, verify the username, and use the cloud serial/web console instead of opening port 22 to `0.0.0.0/0` blindly.

## 5. Secure and update your Linux VPS

Run all commands in this section on the **Linux VPS**.

### 5.1 Identify the system and install updates

**Linux VPS:**
```bash
cat /etc/os-release
uname -mr
hostnamectl
df -h /
free -h

sudo apt update
apt list --upgradable
```

Review the package list, then install updates:

**Linux VPS:**
```bash
sudo apt upgrade
```

If `/var/run/reboot-required` exists after a kernel upgrade, reboot during a safe window (`sudo reboot`) and reconnect via SSH.

### 5.2 Inspect listening services and host firewalls

Before touching any firewall or SSH setting, inspect what is already running:

**Linux VPS:**
```bash
sudo ss -lntup
sudo systemctl status ssh.socket ssh.service --no-pager
sudo ufw status verbose
sudo iptables -S
sudo nft list ruleset
```

> [!WARNING]
> **Do not enable UFW on an OCI Ubuntu instance.** Oracle's Ubuntu images persist baseline `iptables` rules in `/etc/iptables/rules.v4` (managed by `netfilter-persistent`), including internal rules for cloud storage/metadata and catch-all `REJECT --reject-with icmp-host-prohibited` rules at the end of `INPUT` and `FORWARD`. Oracle advises against enabling UFW on OCI Ubuntu images because UFW can conflict with or flush required rules and lock you out. On other Ubuntu VMs, review the provider's requirements and existing host firewall before enabling UFW. Allow SSH and required infrastructure traffic, confirm console recovery, and verify the resulting rules; no firewall change is universally safe.

On Ubuntu 24.04 LTS, `ssh.service` may report `inactive (dead)` when idle while `ssh.socket` is `active (listening)` because Ubuntu 24.04 uses systemd socket activation. On Ubuntu 22.04 LTS, `ssh.service` runs continuously.

### 5.3 Harden SSH safely without locking yourself out

> [!CAUTION]
> Keep your current working SSH terminal open until you have verified a brand-new SSH login in a second terminal, and confirm you can access your cloud provider's web or serial console before reloading SSH.

Inspect existing drop-in files in `/etc/ssh/sshd_config.d/`:

**Linux VPS:**
```bash
ls -la /etc/ssh/sshd_config.d/
```

OpenSSH uses **first-obtained-value-wins** semantics (`man sshd_config`): once `sshd` reads a keyword, later occurrences are ignored. Because cloud images frequently include drop-in files such as `50-cloud-init.conf` or `60-cloudimg-settings.conf` (included at the top of `/etc/ssh/sshd_config` in lexicographical order), a late-sorting filename like `99-hardening.conf` can be silently overridden.

Confirm that key authentication works for a non-root administrator before changing SSH. Create a new drop-in only if this path is absent; if it already exists, back up the original in a unique private directory and review it manually rather than overwriting it.

**Linux VPS:**
```bash
if sudo test -e /etc/ssh/sshd_config.d/01-hardening.conf ||
   sudo test -L /etc/ssh/sshd_config.d/01-hardening.conf; then
  echo "STOP: existing configuration; back it up and review it manually."
else
  sudo tee /etc/ssh/sshd_config.d/01-hardening.conf >/dev/null <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
EOF
fi
```

Do not proceed until the intended file contents are confirmed.

Validate **both** syntax (`sshd -t`) and the **effective active configuration** (`sshd -T`, including `-C` to evaluate any `Match` blocks for your login user). On Ubuntu 24.04 socket-activated systems, `/run/sshd` may not exist until `sshd` runs once, so create it first if needed:

**Linux VPS:**
```bash
sudo mkdir -p /run/sshd
sudo sshd -t
printf '%s\n' "$SSH_CONNECTION"
id -un
```

The four fields of `SSH_CONNECTION` are the client address as seen by the VPS, client port, server address, and server port. Keep these values private. Use the actual non-root login user, client address, resolved source hostname (or numeric source address when no applicable hostname is used), server address, and server port in the following example. Do not use localhost for a remote connection. Repeat for all relevant management contexts and verify any root-specific `Match` rules; see the [OpenSSH daemon manual](https://man.openbsd.org/sshd).

**Linux VPS (replace every uppercase placeholder):**
```bash
sudo sshd -T -C 'user=LOGIN_USER,addr=CLIENT_IP,host=CLIENT_HOST,laddr=SERVER_IP,lport=SERVER_PORT' |
  grep -E '^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin|pubkeyauthentication) '
```

Expected output for a correctly configured non-root login:
```text
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
```

Confirm `passwordauthentication`, `kbdinteractiveauthentication`, and `permitrootlogin` all report `no`, and `pubkeyauthentication` reports `yes`. If any of those four directives differs from the expected value above, an earlier drop-in or `Match` block is overriding it; inspect `/etc/ssh/sshd_config` and `/etc/ssh/sshd_config.d/` before proceeding.

Only after both `sshd -t` and `sshd -T -C` match your intent, reload SSH. Note the difference between reloading authentication/config settings (reloading the service) and changing listening ports or addresses (restarting `ssh.socket` on Ubuntu 24.04):

**Linux VPS (Ubuntu 22.04 and 24.04, for authentication/config changes):**
```bash
sudo systemctl reload ssh.service
```

If the service is genuinely inactive on a socket-activated system, confirm `ssh.socket` is listening and check the configuration when a new connection activates the service. Do not treat a failed reload as success.

**Linux VPS (Ubuntu 24.04 with `ssh.socket`, only if you also changed `Port` or `ListenAddress`):**
```bash
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
```

Open a **second** terminal on your local computer and verify you can still log in with your SSH key before closing the first session. Also verify password and keyboard-interactive authentication are not offered for that connection (inspect verbose SSH output with public-key authentication disabled and batch mode enabled; do not submit passwords). If validation fails, restore the previous file from backup or remove only the newly created drop-in, validate with `sshd -t`, and reload the appropriate SSH service using the open session or cloud recovery console. Retest a new login before closing the recovery session.

Optional hardening once Tailscale is working in Section 6:
- Enable automatic security patches with `sudo apt install unattended-upgrades && sudo dpkg-reconfigure -plow unattended-upgrades`.
- Restrict SSH further by allowing TCP 22 only over `tailscale0` (or using Tailscale SSH) and removing the public TCP 22 cloud rule, while keeping your cloud provider's web/serial console available as your out-of-band recovery path.

### 5.4 Record the expected public egress

**Linux VPS:**
```bash
curl -4 --noproxy '*' --max-time 10 --fail --silent --show-error https://ipinfo.io/ip
echo
```

If your VPS has IPv6 configured, also check IPv6 egress:

**Linux VPS:**
```bash
curl -6 --noproxy '*' --max-time 10 --fail --silent --show-error https://ipv6.icanhazip.com/
```

These commands query external services and disclose the VPS's public IP to those operators. Record the returned addresses privately so you can verify exact matches from your client devices later.

## 6. Install Tailscale and advertise an exit node

Run all commands in this section on the **Linux VPS**.

### 6.1 Install the official client on the VPS

Review the [official Tailscale Linux installation guide](https://tailscale.com/docs/install/linux). You can add Tailscale's signed APT repository manually or download the official installer to a private temporary file and inspect it first:

**Linux VPS:**
```bash
if INSTALLER=$(mktemp) && curl -fsSL https://tailscale.com/install.sh -o "$INSTALLER" && [ -s "$INSTALLER" ]; then
  less "$INSTALLER"
else
  [ -z "${INSTALLER:-}" ] || rm -f "$INSTALLER"
  unset INSTALLER
  echo "Download failed; STOP."
fi
```

Only after confirming the download succeeded and reviewing the script's contents, run it and delete the temporary file:

**Linux VPS:**
```bash
if [ -n "${INSTALLER:-}" ] && [ -s "$INSTALLER" ]; then
  sh "$INSTALLER"
  status=$?
  rm -f "$INSTALLER"
  unset INSTALLER
  (exit "$status")
else
  echo "STOP: no reviewed installer available."
fi
```

Never run install scripts copied from unofficial mirrors, blogs, or forum comments.

Confirm the daemon is running and authenticate the VPS to your tailnet:

**Linux VPS:**
```bash
sudo systemctl status tailscaled --no-pager
sudo tailscale up
```

Open the printed authentication URL in your own browser, sign in to your tailnet, and never share that URL. Verify the VPS appears in the [Tailscale admin console](https://login.tailscale.com/admin/machines).

### 6.2 Enable forwarding safely

An exit node must forward IP packets from `tailscale0` out to the internet. First inspect your current kernel forwarding settings, default IPv4/IPv6 routes, and both IPv4/IPv6 firewall rules (`iptables`, `ip6tables`, and `nftables`):

**Linux VPS:**
```bash
sysctl net.ipv4.ip_forward net.ipv6.conf.all.forwarding
ip -4 route show default
ip -6 route show default
sudo iptables -L FORWARD -v -n --line-numbers
sudo ip6tables -L FORWARD -v -n --line-numbers
sudo nft list ruleset
```

Check two things before enabling forwarding:
1. Firewall `FORWARD` policy (IPv4 and IPv6): confirm neither `iptables`/`ip6tables` nor `nftables` has an open `ACCEPT` policy forwarding arbitrary traffic between public interfaces. Tailscale inserts its own `ts-forward` rules to handle `tailscale0` traffic. On OCI Ubuntu images, check whether a catch-all `REJECT` rule sits *above* `ts-forward`; if forwarded traffic fails later, inspect rule ordering rather than flushing all firewall rules.
2. IPv6 SLAAC (`accept_ra`) preflight: setting `net.ipv6.conf.all.forwarding = 1` tells Linux to act as a router, which causes the kernel to stop accepting IPv6 Router Advertisements (SLAAC). If `ip -6 route show default` shows an IPv6 default route learned via SLAAC (commonly marked `proto ra`), configure `net.ipv6.conf.<iface>.accept_ra = 2` (replacing `<iface>` with your primary interface such as `eth0` or `ens3`) **before** applying `net.ipv6.conf.all.forwarding = 1` so you do not drop IPv6 connectivity.

Record the existing forwarding values and any SLAAC interface's `accept_ra` value privately for rollback. Confirm the persistent network configuration with your provider or network manager. See the [Linux kernel IP sysctl documentation](https://docs.kernel.org/networking/ip-sysctl.html).

Create `/etc/sysctl.d/99-tailscale.conf` only if it is absent. **Before running the block**, set `RA_IFACE` to the actual SLAAC interface identified in preflight (for example, `ens3`); leave it empty only if no interface needs this exception. The router-advertisement setting is written first, so it is applied before forwarding.

**Linux VPS:**
```bash
RA_IFACE=''  # Edit this first if the VPS uses SLAAC IPv6.
if sudo test -e /etc/sysctl.d/99-tailscale.conf ||
   sudo test -L /etc/sysctl.d/99-tailscale.conf; then
  echo "STOP: existing sysctl configuration; review it before editing."
elif [ -n "$RA_IFACE" ] && ! ip link show dev "$RA_IFACE" >/dev/null 2>&1; then
  echo "STOP: SLAAC interface not found."
else
  {
    if [ -n "$RA_IFACE" ]; then
      printf 'net.ipv6.conf.%s.accept_ra = 2\n' "$RA_IFACE"
    fi
    printf '%s\n' 'net.ipv4.ip_forward = 1' 'net.ipv6.conf.all.forwarding = 1'
  } | sudo tee /etc/sysctl.d/99-tailscale.conf >/dev/null &&
    sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
fi
```

Verify the actual runtime values using `sysctl net.ipv4.ip_forward net.ipv6.conf.all.forwarding` (both should report 1), and verify `accept_ra` on the relevant interface. Re-run `ip -6 route show default` and test IPv6 egress if available. Stop if values or routes are wrong. Verify persistence after a controlled reboot; if the provider's network manager resets the setting, consult its documentation. To roll back, restore the recorded original runtime values and persistent configuration; do not disable forwarding if other services require it.

<details>
<summary><strong>Optional: UDP GRO forwarding optimization (Linux kernel 6.2+)</strong></summary>

On Linux kernel 6.2+ (Ubuntu 24.04 LTS and Ubuntu 22.04 HWE), Tailscale v1.54+ may log an optional performance notice in `tailscale status` recommending UDP Generic Receive Offload (GRO) forwarding on the primary network interface (see [Tailscale performance best practices](https://tailscale.com/docs/reference/best-practices/performance)). This optimization is optional and depends on your virtual NIC driver supporting both `rx-udp-gro-forwarding` and `rx-gro-list`.

First check whether `ethtool` is installed and whether your primary interface supports these features:

```bash
command -v ethtool >/dev/null || sudo apt install -y ethtool
NETDEV=$(ip -o route get 8.8.8.8 | awk '{for (i=1; i<NF; i++) if ($i=="dev") print $(i+1)}')
ethtool -k "$NETDEV" | grep -E 'rx-udp-gro-forwarding|rx-gro-list'
```

If both features appear and are not marked `[fixed]`, enable them:

```bash
sudo ethtool -K "$NETDEV" rx-udp-gro-forwarding on rx-gro-list off
```

If your NIC does not support these offload flags, skip this optimization; your exit node will still work. To persist supported settings across reboots on Ubuntu systems using `networkd-dispatcher` without overwriting an existing script:

```bash
test -d /etc/networkd-dispatcher/routable.d || sudo apt install -y networkd-dispatcher
if sudo test -e /etc/networkd-dispatcher/routable.d/50-tailscale; then
  echo "Existing 50-tailscale script found; review it instead of overwriting."
else
  printf '#!/bin/sh\nethtool -K %s rx-udp-gro-forwarding on rx-gro-list off\n' "$NETDEV" |
    sudo tee /etc/networkd-dispatcher/routable.d/50-tailscale >/dev/null
  sudo chmod 755 /etc/networkd-dispatcher/routable.d/50-tailscale
  sudo /etc/networkd-dispatcher/routable.d/50-tailscale
fi
```

</details>

### 6.3 Advertise, approve, and manage key expiry

Because the VPS is already connected from Section 6.1, run `tailscale set` to advertise it as an exit node without needing another `tailscale up`:

**Linux VPS:**
```bash
sudo tailscale set --advertise-exit-node
tailscale status
tailscale ip -4
```

Note on `tailscale up` vs. `tailscale set`: running bare `tailscale up` with **no flags** reconnects while preserving existing settings. Passing *some* flags to `tailscale up` without repeating all previously configured non-default flags triggers Tailscale's accidental-revert protection error. Use `tailscale set` for incremental setting changes.

Finish approval in the [Tailscale admin console](https://login.tailscale.com/admin/machines):
1. Locate your VPS in the **Machines** list (it will show an **Exit Node** badge).
2. Open the **`...`** menu, select **Edit route settings** (or **Edit exit node**), enable **Use as exit node**, and save.
3. If your tailnet uses custom ACLs or grants, confirm authorized users have permission to reach `autogroup:internet`. Do not open your ACL to everyone unnecessarily.
4. Plan for key expiry: Tailscale normally defaults to 180-day node-key expiry, but the tailnet policy and device type may differ. Confirm the actual expiry in the admin console. According to Tailscale documentation, when an exit node's key expires, clients pinned to that exit node stop routing internet traffic rather than falling back to direct internet. For a dedicated VPS exit node protected by MFA and ACLs, either schedule a reminder ahead of the actual expiry date or explicitly choose **Disable key expiry** in the **`...`** menu, accepting that a compromised node credential could stay valid longer. Review and revoke unused devices.

### 6.4 Confirm the server baseline

**Linux VPS:**
```bash
tailscale status
tailscale netcheck
sudo ss -ulnp | grep tailscaled
sudo systemctl is-active tailscaled
```

Sanitized example of healthy `tailscale status` and `tailscale netcheck` output:
```text
# tailscale status (example placeholders)
100.64.0.1   personal-exit-node   user@   linux   -
100.64.0.2   my-laptop            user@   macOS   active; direct 198.51.100.24:41641

# tailscale netcheck (example)
Report:
  * UDP: true
  * IPv4: yes, 203.0.113.10:41641
  * IPv6: no, but OS has support
  * Nearest DERP: Singapore
```

`tailscale netcheck` reports whether UDP is reachable, your NAT mapping type, and latencies to nearby DERP relay servers. `tailscaled` usually listens on UDP port 41641 locally, though your NAT-mapped external port may differ. A direct peer-to-peer path gives better throughput, while an encrypted DERP relay over TCP 443 is a safe automatic fallback.

## 7. Connect your devices

Each client device selects an exit node independently. Always verify egress separately on each device and each network (Wi-Fi, Ethernet, cellular).

### 7.1 macOS GUI (recommended for beginners)

1. Install Tailscale from [Tailscale Downloads](https://tailscale.com/download). Use only one variant (either Mac App Store or Standalone); do not install both.
2. Sign in to your tailnet and approve the macOS system VPN configuration prompt.
3. Click the Tailscale menu bar icon and select **Exit Node > `personal-exit-node`** (your VPS name).
4. Leave **Allow Local Network Access** disabled unless you specifically need local printers or NAS shares on a trusted LAN.
5. Verify your public IPv4, IPv6, and DNS in [Section 8](#8-verify-the-route-ipv4-ipv6-and-dns).

### 7.2 macOS CLI (optional)

If `tailscale` is not in your `PATH`, follow the [official macOS CLI integration guide](https://tailscale.com/docs/reference/tailscale-cli) for your installed variant (Mac App Store and Standalone builds expose the CLI differently; the Standalone bundle binary lives at `/Applications/Tailscale.app/Contents/MacOS/Tailscale`).

Once the CLI is available and the app is signed in, check status and select your exit node:

**Mac Terminal:**
```bash
tailscale version
tailscale status
tailscale set --exit-node=personal-exit-node
tailscale status
```

If the hostname is ambiguous, use the VPS's Tailscale IPv4 (`100.x.y.z`) from `tailscale status` or the admin console. Never enter the VPS's public IP address here.

### 7.3 Linux, Windows, Android, and iOS overview

- On Linux, install the official package, sign in with `sudo tailscale up`, and run `sudo tailscale set --exit-node=personal-exit-node`.
- On Windows, install the official client, sign in, open the system tray icon, and choose **Exit Node > `personal-exit-node`**.
- On Android and iOS, install the official app, sign in, accept the OS VPN prompt, and select your exit node inside the app.

See [Section 18: Platform appendices](#18-platform-appendices) for OS-specific DNS, routing, and kill-switch commands.

## 8. Verify the route, IPv4, IPv6, and DNS

Never trust a "Connected" status icon alone. Verify the actual egress path.

### 8.1 Public IPv4 check

**Mac or Linux client:**
```bash
curl -4 --noproxy '*' --max-time 10 --fail --silent --show-error https://ipinfo.io/ip
echo
```

**Windows PowerShell:**
```powershell
curl.exe -4 --noproxy '*' --max-time 10 --fail --silent --show-error https://ipinfo.io/ip
```

The output must match the VPS public IPv4 address recorded in [Section 5.4](#54-record-the-expected-public-egress). A timeout or a different IP means verification failed. `--noproxy '*'` bypasses shell proxy variables for this test, not the OS VPN tunnel. Check a web browser independently as well.

### 8.2 Routing table check

**Mac Terminal:**
```bash
route -n get 1.1.1.1
route -n get -inet6 2606:4700:4700::1111
tailscale ip -4
```

Sanitized example of macOS `route -n get 1.1.1.1` when the exit node is active:
```text
   route to: 1.1.1.1
destination: default
  interface: utun4
      flags: <UP,DONE,CLONING,STATIC,GLOBAL>
```

**Linux client:**
```bash
ip route get 1.1.1.1
ip -6 route get 2606:4700:4700::1111
tailscale ip -4
```

On macOS, traffic routed through Tailscale normally uses a `utunN` interface instead of `en0`. Because macOS creates multiple `utun` interfaces for system services and other VPNs, verify the interface matches your Tailscale IP (`ifconfig` locally; do not paste raw output publicly) and never hard-code the `utun` number. On Linux, traffic normally routes through `tailscale0` via policy routing (`ip rule list`).

### 8.3 Public IPv6 check

**Mac or Linux client:**
```bash
curl -6 --noproxy '*' --max-time 10 --fail --silent --show-error https://ipv6.icanhazip.com/
```

- If it returns an IPv6 address, verify it matches your VPS's IPv6 egress rather than your local ISP's IPv6 prefix.
- If it fails or times out, check whether your local network and VPS actually have IPv6 connectivity. A failure on an IPv4-only network does **not** prove IPv6 is blocked; record IPv6 as unverified until tested on a genuinely dual-stack network.

### 8.4 DNS check

When an exit node is active, Tailscale routes system DNS through the exit node unless overridden by tailnet DNS settings, browser DNS-over-HTTPS (DoH), security software, or Apple iCloud Private Relay. Read [DNS in Tailscale](https://tailscale.com/docs/reference/dns-in-tailscale) before changing global nameservers.

Inspect DNS locally:

**Cross-platform (Tailscale v1.74+):**
```bash
tailscale dns status
```

**Mac Terminal:**
```bash
scutil --dns
```

**Linux client (systemd-resolved):**
```bash
resolvectl status
```

Then run the extended test at [DNS Leak Test](https://www.dnsleaktest.com/) in each browser you use:
- Resolvers operated by your VPS provider or your configured upstream DNS provider are expected.
- A resolver in a nearby country does not automatically indicate a leak because public DNS providers use anycast routing.
- An unexpected resolver warrants investigation, though it does not by itself prove a leak: Tailscale supports DNS configuration overrides (`Override DNS servers`, Split DNS, and MagicDNS) alongside exit nodes, and browsers may use DoH or iCloud Private Relay. Compare the observed resolver against `tailscale dns status` and your admin console DNS settings.

## 9. Check browsers and stale proxies

### 9.1 WebRTC and browser behavior

Open [BrowserLeaks WebRTC](https://browserleaks.com/webrtc) in each browser you use:
- Compare the public HTTP IP and any public WebRTC IP against your VPS egress.
- Private local IP addresses (or mDNS `.local` hostnames) are different from a leaked public ISP IP, though they still expose local network context.
- A clean result in one browser does not guarantee every other browser, extension, or desktop app behaves identically.
- Incognito/private mode does not alter VPN routing or provide anonymity.
- Check for browser proxy extensions, built-in secure DNS (DoH), QUIC/UDP settings, and iCloud Private Relay. If you tighten WebRTC settings, retest video and voice calls afterward.

### 9.2 Audit stale proxy settings

Tailscale uses an OS tunnel interface and does not need system HTTP or SOCKS proxy settings. Check for leftover proxies that could bypass or break routing.

**Mac Terminal (system proxy settings):**
```bash
scutil --proxy
```

Look for enabled `HTTPEnable`, `HTTPSEnable`, `SOCKSEnable`, or `ProxyAutoConfigEnable` fields. Unrelated keys such as `FTPPassive` do not indicate an active web proxy.

**Mac or Linux client (environment variable names only, hiding secret values):**
```bash
env | cut -d= -f1 | grep -iE 'proxy|^all_proxy$|^no_proxy$'
```

**Mac or Linux client (filenames containing proxy references, without printing secrets):**
```bash
grep -ilE 'proxy' ~/.zshrc ~/.zshenv ~/.zprofile ~/.bashrc ~/.bash_profile ~/.profile ~/.npmrc ~/.gitconfig ~/.curlrc 2>/dev/null
```

For Git, inspect locally with `git config --list --show-origin | grep -i proxy` without sharing output (proxy URLs can contain credentials). Back up any file before editing, remove only confirmed stale entries, open a fresh terminal, and retest. If an old SSH SOCKS tunnel or launch agent is running, verify what owns it before disabling it.

## 10. Reconnect automatically without false confidence

On macOS and iOS, Tailscale supports native [VPN On Demand](https://tailscale.com/docs/features/client/ios-vpn-on-demand). You can enable it in the Tailscale app settings for Wi-Fi, Ethernet, or cellular networks, and allow the app to start at login.

Keep three caveats in mind:
1. Custom rules override defaults: Tailscale documents that enabling custom VPN On Demand rules overrides its built-in default on-demand behavior. Test every network type (home Wi-Fi, unknown Wi-Fi, Ethernet, cellular) after turning custom rules on.
2. Exit-node outage/key expiry vs. client crashes, disconnects, and reboots: Tailscale documentation describes exit-node outages and connector key expiry as expected fail-closed scenarios while the exit node remains selected. Other scenarios (client crashes, manual disconnects, OS reboots, sleep/wake, and network transitions) behave differently and can route traffic directly over your local network unless a separate OS kill switch blocks it. Verify each failure scenario independently on your exact client version and OS.
3. Startup gap: seeing a connected peer list does not prove the exit route is active yet.

Use this startup sequence before opening sensitive apps:
1. Wait for the Tailscale client to initialize after boot or wake.
2. Confirm the intended exit node is selected and active in `tailscale status`.
3. Verify your public egress matches your VPS.
4. Confirm any separate OS kill switch is active.
5. Open applications that require the VPN route.

## 11. Understand kill switches and safe failure

![Kill switch and fail-closed states](assets/killswitch-states.svg)

This section explains how kill switches work and where they fail. It intentionally does **not** ship a paste-and-run root firewall installer. A broken firewall script can block DNS, VPN authentication, and SSH recovery at the same time.

Always distinguish three levels of evidence:
- Documented design: what the OS or Tailscale documentation states the feature is intended to do.
- Measured locally: what you observed on your exact OS version, client version, and network using controlled tests (Section 12).
- Unverified edge cases: boot-time races, sleep/wake transitions, OEM Android variations, IPv6/DNS leaks, and daemon crashes that were not tested with external packet capture.

### 11.1 Six distinct properties

Do not treat these as interchangeable:

| Property | What it actually does |
|---|---|
| VPN auto-connect | Starts the VPN client after login or network change; does not block pre-tunnel packets. |
| Exit-node selection | Tells Tailscale which peer should carry internet traffic when connected. |
| Active internet routing | OS routing table directs default IPv4/IPv6 traffic into the tunnel interface. |
| Firewall enforcement | Kernel packet filter drops non-tunnel traffic even if routes disappear or the client stops. |
| Connection verification | Independent test confirming observed IPv4, IPv6, and DNS match the exit node. |
| Genuine fail-closed behavior | Blocks direct internet packets across boot, sleep/wake, roaming, crashes, and outages. |

### 11.2 Operational states

| State | Meaning |
|---|---|
| OFF | You deliberately allow normal local networking; no custom blocking policy is active. |
| WAITING / UNPROTECTED | VPN or verification is still starting; ordinary traffic is not guaranteed blocked. |
| ARMED | Firewall policy is loaded, and the tunnel and observed egress were verified at a point in time. |
| BLOCKING | Firewall policy is loaded, the tunnel is unavailable, and direct internet access is denied. |
| UNKNOWN | Status could not be confirmed; assume traffic is unprotected until checked. |

### 11.3 Platform-native fail-closed capabilities

Prefer OS-supported mechanisms over custom firewall scripts wherever available. Every row below summarizes **documented design**; verify actual behavior on your own device before relying on it.

| Platform | Documented native fail-closed support | Practical notes and unverified edge cases |
|---|---|---|
| Android | OS Settings > VPN > Tailscale > **Always-on VPN** + **Block connections without VPN** | Requires an active exit node or all general internet breaks. Temporarily disable for captive portals or reauthentication. OEM skins and LAN-access toggles can vary; test on your exact device. |
| iOS | No user-accessible hard kill switch on consumer devices | Hard always-on lockdown requires supervised MDM. VPN On Demand reconnects automatically but does not guarantee zero leaked packets during transitions. |
| macOS | No built-in Tailscale kill switch | VPN On Demand handles reconnection only. Maintained third-party firewalls (e.g., Little Snitch, LuLu) can enforce app-level policies without hand-rolling PF, subject to their own boot/update limits. |
| Linux | Advanced: `nftables` or `iptables` | Possible by restricting outbound traffic to `tailscale0` plus `tailscaled` UID/fwmark; treat as experimental until tested with a local recovery console and packet capture. |
| Windows | Advanced: Windows Filtering Platform / Firewall | No one-click Tailscale kill switch; requires custom firewall rules and independent verification. |

### 11.4 Allowing recovery traffic without opening leaks

Any fail-closed firewall must allow the encrypted transport and control-plane packets Tailscale needs to authenticate and reconnect (coordination HTTPS over TCP 443, STUN over UDP 3478, WireGuard UDP 41641, and bootstrap DNS) while blocking ordinary apps from using those same ports directly.

- Blocking all physical-interface traffic prevents Tailscale from reconnecting (reconnection deadlock).
- Allowing all outbound TCP 443 or UDP 53 lets browsers and apps bypass the tunnel.
- Tailscale coordination and DERP IP addresses change over time, so static IP allowlists eventually break.
- Dynamic tunnel names (`utunN`) change across reboots; allowing all `utun*` interfaces does not verify the tunnel belongs to Tailscale.
- Local DHCP, IPv6 Neighbor Discovery, and captive portals need explicit policy decisions.

### 11.5 Captive portals (hotel and airport Wi-Fi)

Captive portals intercept HTTP/DNS requests on the local network before granting internet access, which conflicts with exit nodes and strict kill switches:
1. Close sensitive apps and pause background network activity first; ordinary traffic may be exposed while protection is off. Temporarily disable any kill switch or Android "Block connections without VPN" setting, and set **Exit Node > None** (or disconnect Tailscale).
2. Complete the captive portal login in a clean browser window.
3. Reconnect Tailscale, reselect your exit node, and re-enable your kill switch.
4. Re-verify public IPv4/DNS before opening sensitive apps.

<details>
<summary><strong>Advanced research notes: macOS Packet Filter (PF)</strong></summary>

> [!CAUTION]
> PF on macOS is a low-level BSD firewall whose syntax and behavior differ from upstream OpenBSD. Never flush all rules (`pfctl -F all`), overwrite `/etc/pf.conf`, or disable Apple's built-in anchors (`com.apple/*`). Read `man pf.conf` and `man pfctl` on your exact macOS release.

Start with read-only inspection only:

```bash
sudo pfctl -s info
sudo pfctl -sr
sudo pfctl -s Anchors
```

Keep the output private. Seeing `Status: Enabled` does not prove your custom rules are active, and a message about unavailable ALTQ support is normal on macOS.

Any custom macOS PF design must address all of these failure modes before relying on it:
- Dedicated root-owned anchor loaded without altering Apple's system anchors.
- Syntax-only validation (`pfctl -nf`) and a tested, offline, timed rollback before activation.
- Dynamic `utunN` interface verification (never hard-coded) and physical-interface roaming (`en0`, Ethernet, hotspot).
- Boot-time protection gaps (a delayed-arm script leaves an unprotected startup window and must be labeled honestly).
- Sleep/wake (including Dark Wake / Power Nap) and firewall state-table flushing so pre-existing connections do not stay open.
- IPv6 rules alongside IPv4 rules without breaking local link operation.
- Safe handling of daemon crashes and macOS updates.

</details>

## 12. Test failure and recovery

Test on a local machine with an offline recovery plan. Close sensitive applications first and use only neutral public test targets (`1.1.1.1`, `2606:4700:4700::1111`, `example.com`).

### 12.1 Baseline checks

1. Confirm IPv4 (and IPv6, if enabled) matches your VPS egress.
2. Confirm `tailscale status`, routing tables, DNS resolvers, and browser WebRTC behavior.
3. For an intentionally unprotected baseline only, close sensitive apps, disarm any custom guard via its documented OFF control, select **Exit Node > None**, and verify ordinary internet. Reselect the VPS and reverify egress before rearming the guard.

### 12.2 Controlled negative test (only if you have a kill switch configured)

1. Confirm your kill switch is loaded and active.
2. Disconnect Tailscale using its normal control while leaving the kill switch armed.
3. Run neutral raw-IP and DNS probes:

**Mac Terminal:**
```bash
route -n get 1.1.1.1
nc -4 -G 4 -zv 1.1.1.1 443
nc -6 -G 4 -zv 2606:4700:4700::1111 443
dig @1.1.1.1 example.com A +time=2 +tries=1
```

**Linux client:**
```bash
ip route get 1.1.1.1
nc -4 -w 4 -zv 1.1.1.1 443
nc -6 -w 4 -zv 2606:4700:4700::1111 443
dig @1.1.1.1 example.com A +time=2 +tries=1
```

Timeouts match blocking, though they can also indicate an upstream outage. An IPv6 "no route" result on an IPv4-only network is not proof of IPv6 firewall blocking. Three blocked probes are a useful sanity check, not proof that every protocol is blocked.

4. Reconnect Tailscale and confirm your VPS egress returns. If reconnection deadlocks, trigger your offline recovery path instead of disabling unrelated OS security features.
5. Test deliberate OFF separately to verify only your custom policy is removed and ordinary networking returns.

### 12.3 Full test matrix

| Scenario | Evidence to verify |
|---|---|
| Normal VPN active | Route uses tunnel, IPv4/IPv6 match VPS, expected DNS resolvers. |
| Exit-node outage or key expiry | Key-expiry behavior is [documented](https://tailscale.com/docs/features/exit-nodes/troubleshooting); test outages separately. Before stopping any VPS service on a disposable test server, confirm independent recovery access and plan to restore the service afterward. |
| Client crash or forced stop | Verify separately from exit-node outage; without an OS kill switch, traffic typically falls back to direct internet. |
| Manual client disconnect | With kill switch armed, probes fail; without kill switch, direct internet resumes. |
| Client reconnect | Intended exit node restored; kill switch remains armed if configured. |
| Reboot / login | Measure startup window; confirm whether traffic is blocked before tunnel is ready. |
| Sleep/wake and Wi-Fi roam | New interface detected; retest egress and DNS. |
| Ethernet or cellular hotspot | Repeat positive and negative checks on the alternate interface. |
| Dual-stack IPv6 network | Distinguish tunneled IPv6, blocked IPv6, and unavailable IPv6. |
| Browser and DNS | Retest DNS Leak Test, WebRTC, and browser DoH/iCloud Private Relay. |
| OS or Tailscale update | Repeat baseline and recovery checks after upgrades. |

For rigorous transition testing, observe traffic externally with packet capture (`tcpdump` on a test router) rather than relying only on periodic browser IP checks.

## 13. Optional one-click controls

Once the manual workflow is dependable, you can build or adopt a lightweight menu-bar utility or desktop shortcut. This is optional and not required to use Tailscale.

| Action | Intended behavior |
|---|---|
| Use VPN | Select the designated exit node, verify route and public egress, and enable an optional reviewed guard if requested. |
| Ordinary network | Ask for confirmation, disarm any custom guard first, verify its rules are removed, clear the exit node, and optionally disconnect Tailscale. |
| Reconnect | Restore the exit node without silently disarming an active guard. |
| Verify | Measure current public egress and real guard state, and show a verification timestamp. |
| Emergency OFF | Remove only the custom guard rules without touching unrelated VPNs or Apple/OS security controls. |
| Quit menu | Exit the UI without changing active network settings. |

Separate the UI process from any privileged firewall helper. Never store an administrator password in a script or grant broad passwordless `sudo` to a user-writable file. Display pending, blocked, unknown, and stale-check states plainly.

## 14. Performance and troubleshooting

### 14.1 Troubleshooting decision tree

Work from the server outward, changing one thing at a time:

```mermaid
flowchart TD
    A["1. Reach VPS via SSH or cloud console?"] -->|No| A1["Check VM power state, public IP, cloud firewall, and console logs"]
    A -->|Yes| B["2. Does the HTTPS IPv4 check from Section 5.4 work ON the VPS?"]
    B -->|No| B1["Fix VPS gateway, cloud egress rules, or VPS DNS"]
    B -->|Yes| C["3. Is tailscaled active and approved as exit node?"]
    C -->|No| C1["Check systemctl status tailscaled, Admin approval, key expiry, and ACLs"]
    C -->|Yes| D["4. Does tailscale ping personal-exit-node succeed on client?"]
    D -->|No| D1["Check client login, competing VPNs, and local firewall"]
    D -->|Yes| E["5. Does the HTTPS IPv4 check from Section 8.1 work on client?"]
    E -->|No| E1["Check ip_forward, OCI iptables FORWARD order, and tailscale dns status"]
    E -->|Yes| F["Verify IP matches VPS, then check IPv6, DNS leaks, and WebRTC"]
```

### 14.2 Diagnostic commands

**Linux VPS:**
```bash
tailscale status
tailscale netcheck
sudo systemctl status tailscaled --no-pager
sudo journalctl -u tailscaled --since "15 minutes ago" --no-pager
sudo iptables -L FORWARD -v -n --line-numbers
```

**Local computer:**
```bash
tailscale status
tailscale ping personal-exit-node
tailscale netcheck
tailscale dns status
```

Inspect logs locally and redact IPs, hostnames, and tailnet identifiers before asking for help online.

### 14.3 Common symptoms and fixes

| Symptom | Likely cause and next step |
|---|---|
| `tailscale up` with flags errors about non-default flags | Use `tailscale set` for incremental changes, or pass all active non-default flags (bare `tailscale up` with no flags preserves existing settings). |
| SSH times out | Check VM state, public IP, cloud security rule for your current admin IP, and route table; use provider console. |
| SSH hardening drop-in had no effect | Check `sudo sshd -T`; an earlier drop-in (such as `50-cloud-init.conf`) likely took precedence under OpenSSH's first-value-wins rule. Use `01-hardening.conf`. |
| `systemctl status ssh` shows inactive on Ubuntu 24.04 | Normal for socket activation; check `systemctl status ssh.socket`. |
| `sshd -t` fails complaining about `/run/sshd` | Run `sudo mkdir -p /run/sshd` and re-run `sudo sshd -t`. |
| Exit node missing in client menu | Confirm `ip_forward`, `--advertise-exit-node`, Admin Console approval, and ACL `autogroup:internet`. |
| Connected to exit node, but zero internet | Check VPS egress, `ip_forward`, OCI `iptables` `FORWARD` `REJECT` ordering, or expired exit-node key. |
| Connected to tailnet, but ordinary IP still shown | Exit node is not selected, another VPN owns the default route, or iCloud Private Relay is active in Safari. |
| Slow throughput or high latency | Check `tailscale status` for `relay` vs. `direct`, check region distance, optionally enable UDP GRO (`ethtool`) if supported, and check UDP 41641. |
| VPS lost IPv6 after enabling forwarding | Add `net.ipv6.conf.<iface>.accept_ra = 2` for SLAAC interfaces and reload sysctl. |
| DNS resolves via local ISP | Check `tailscale dns status`, browser DoH settings, and local security software. |
| Kill switch blocks VPN reconnection | Use your tested offline recovery path; review bootstrap DNS/443/41641 policy. |
| Multiple VPN clients active | Disconnect competing VPN clients deliberately; stacked VPN tunnels cause unpredictable routing and leaks. |

See [Tailscale exit node troubleshooting](https://tailscale.com/docs/features/exit-nodes/troubleshooting) for additional cases.

## 15. Maintenance schedule and cost control

| Cadence | Tasks |
|---|---|
| Weekly | Check VPS reachability, `tailscale status`, disk space, and pending security updates. Verify cloud billing alerts and active usage. |
| Monthly | Review the Tailscale Machines list and revoke unused devices. Check cloud storage volumes, snapshots, and public IPs for unexpected charges. |
| Before the device's actual key-expiry date (if enabled) | Renew the VPS Tailscale key (`sudo tailscale up --force-reauth --advertise-exit-node`, including any other active non-default flags, via a non-tailnet SSH or console session) before expiry triggers an outage. |
| After OS or Tailscale updates | Confirm exit-node advertisement/approval, re-verify IPv4/IPv6/DNS on each client, and retest any kill switch and recovery path. |

**Linux VPS health check:**
```bash
df -h /
sudo du -xhd1 /var 2>/dev/null | sort -hr | head -15
sudo apt update
apt list --upgradable
```

Filesystem usage does not always match billed cloud capacity (for example, a mostly empty 100 GB boot volume is still billed as 100 GB). Treat your cloud provider's billing dashboard as the source of truth.

## 16. Rollback and decommission

Know how to undo each change before you make it.

### 16.1 Return a client to normal networking

1. If you use a custom kill switch or Android "Block connections without VPN", disable it deliberately first and confirm its rules are removed.
2. In the Tailscale client, select **Exit Node > None** (or run `tailscale set --exit-node=` on CLI clients; use `sudo` on Linux).
3. If you also want to disconnect from your tailnet, run `tailscale down` (or disconnect in the GUI).
4. Verify ordinary internet connectivity works as expected.

### 16.2 Stop serving as an exit node

Notify any other authorized users first so they can switch off the exit node.

**Linux VPS:**
```bash
sudo tailscale set --advertise-exit-node=false
```

Remove exit-node approval in the Tailscale admin console. Keep SSH access working. Only revert `/etc/sysctl.d/99-tailscale.conf` if no other service on the VM needs IP forwarding.

### 16.3 Decommission cloud resources

1. Back up any data you want to keep.
2. Log out of Tailscale (`sudo tailscale logout`) and remove the machine from the Tailscale admin console. Note that `tailscale logout` revokes the node's session but does **not** uninstall Tailscale; if you plan to keep the VM for other work, uninstall the package separately (`sudo apt remove tailscale` or `sudo apt purge tailscale`).
3. Terminate the VM in your cloud console.
4. Check separately for leftover boot volumes, detached block storage, snapshots, reserved public IPs, and NAT gateways, which can remain billable after VM deletion.
5. Confirm the dedicated SSH key pair is not used for any remaining host, revoke its access where necessary, and remove only the two explicitly identified key files if no longer needed. Confirm the final cloud billing summary shows zero unexpected resources.

## 17. Security checklist

- [ ] MFA enabled on both the cloud provider account and Tailscale identity provider.
- [ ] Billing budget/alerts configured; free-tier or paid limits verified.
- [ ] Unique passphrase-protected `ed25519` SSH key created; private key never uploaded or committed.
- [ ] Cloud firewall allows only required inbound ports (SSH restricted to admin IP; no public proxy ports).
- [ ] Cloud web/serial console recovery tested before modifying SSH or host firewall rules.
- [ ] Ubuntu 24.04 `ssh.socket` and OCI `iptables` baseline respected; SSH hardening uses a first-loaded drop-in (`01-hardening.conf`) verified with `sshd -T`.
- [ ] Tailscale installed from official sources (using `mktemp` + inspection or official APT repo).
- [ ] `FORWARD` chain inspected before enabling IP forwarding; IPv6 `accept_ra = 2` checked for SLAAC hosts.
- [ ] Exit node approved in Admin Console, ACLs scoped, and key-expiry plan decided.
- [ ] Public IPv4, IPv6 (on a dual-stack network), DNS, WebRTC, and stale proxy settings verified on every client.
- [ ] Exit-node outage, manual disconnect, reboot, and rollback tested on your own devices.
- [ ] No private IPs, SSH keys, auth URLs, tokens, or raw logs shared publicly.

## 18. Platform appendices

<details>
<summary><strong>macOS</strong></summary>

Choose either the Mac App Store build or the Standalone build from [Tailscale Downloads](https://tailscale.com/download), not both. Follow [Tailscale CLI setup](https://tailscale.com/docs/reference/tailscale-cli) for terminal access (the Standalone binary lives at `/Applications/Tailscale.app/Contents/MacOS/Tailscale`). Verify DNS and routing with `tailscale dns status`, `scutil --dns`, `route -n get 1.1.1.1`, and `scutil --proxy`. macOS has no built-in Tailscale kill switch (VPN On Demand handles reconnection only), and Safari users should watch for iCloud Private Relay.

</details>

<details>
<summary><strong>Linux (desktop/laptop client)</strong></summary>

Install from [Tailscale Linux docs](https://tailscale.com/docs/install/linux), sign in with `sudo tailscale up`, and select the exit node with `sudo tailscale set --exit-node=personal-exit-node`. Verify DNS and routing with `tailscale dns status`, `resolvectl status`, `ip route get 1.1.1.1`, and `ip -6 route get 2606:4700:4700::1111`. Use `nc -4 -w 4 -zv 1.1.1.1 443` for timeout probes (`-w` instead of macOS `-G`). Advanced users can build `nftables` or `iptables` fail-closed rules scoped to `tailscale0` and `tailscaled` UID/fwmark, verified locally.

</details>

<details>
<summary><strong>Windows</strong></summary>

Install from [Tailscale Downloads](https://tailscale.com/download), sign in, and select the exit node from the system tray icon or via `tailscale set --exit-node=personal-exit-node` in PowerShell. Check egress and DNS with `curl.exe -4 --noproxy '*' https://ipinfo.io/ip` (use `curl.exe`, because `curl` is an alias for `Invoke-WebRequest` in Windows PowerShell), `tailscale dns status`, and `ipconfig /all`. Windows has no one-click Tailscale kill switch; strict fail-closed enforcement requires Windows Defender Firewall or WFP rules.

</details>

<details>
<summary><strong>Android</strong></summary>

Install from Google Play or F-Droid, sign in, accept the VPN prompt, and select your exit node inside the app. For Android's documented native kill switch, open **Settings > Network & internet (or Connections) > VPN > Tailscale (gear icon)**, enable **Always-on VPN**, then enable **Block connections without VPN**. Select your exit node first, disable the block toggle briefly when signing into captive portals, and test actual blocking behavior on your device.

</details>

<details>
<summary><strong>iOS / iPadOS</strong></summary>

Install from the App Store, sign in, approve the VPN profile, and select your exit node in the app. Configure **VPN On Demand** inside the Tailscale app for Wi-Fi and cellular reconnection. Consumer iOS devices do not provide a user-accessible hard kill switch without supervised MDM. Check whether iCloud Private Relay is enabled if Safari reports an unexpected egress IP.

</details>

## 19. FAQ

**Does a self-hosted VPS VPN make me anonymous?**  
No. Your cloud provider knows your billing identity, and websites still receive cookies, account logins, and browser fingerprints. A self-hosted VPS VPN protects traffic on untrusted networks and gives you control over your egress region and server configuration.

**Why did my internet stop working completely when I turned off my VPS?**  
By design, Tailscale documentation describes exit-node outages and expired keys as failing closed rather than silently falling back to your local network while the exit node remains selected. Select **Exit Node > None** to restore ordinary internet access.

**Do I need to open UDP port 41641 in my cloud firewall?**  
Usually no. Tailscale negotiates direct connections through NAT or falls back to encrypted DERP relays over TCP 443. Opening UDP 41641 inbound on the VPS can help establish direct connections more reliably when clients sit behind strict NATs.

**Why do some websites show CAPTCHAs or block my VPS IP?**  
Cloud VPS IP ranges belong to data centers rather than residential ISPs. Automated anti-abuse systems frequently flag data-center IPs.

**Can I run another VPN at the same time as Tailscale?**  
Avoid running two system-wide VPN clients simultaneously. They compete over default routes, DNS resolvers, and virtual interfaces, leading to silent leaks or broken connectivity.

## 20. Glossary

| Term | Definition |
|---|---|
| ACL / Grants | Access control rules in the Tailscale admin console that define which users and devices can reach which peers or `autogroup:internet`. |
| DERP (Designated Encrypted Relay for Packets) | Tailscale's encrypted HTTPS (TCP 443) relay servers used when two peers cannot establish a direct UDP connection. |
| Exit node | A Tailscale device configured to forward general public internet traffic for other authorized devices on the tailnet. |
| Fail-closed | A design where traffic is blocked rather than sent directly over the local network when the VPN path fails. |
| MagicDNS | Tailscale's built-in DNS service that resolves tailnet device names automatically. |
| NAT traversal | Techniques (such as STUN over UDP 3478) that let peers behind firewalls establish direct encrypted connections. |
| PF anchor | A named sub-ruleset in macOS/BSD Packet Filter that isolates custom rules from the main system firewall configuration. |
| SLAAC | Stateless Address Autoconfiguration, a mechanism where Linux hosts configure IPv6 addresses and default routes from Router Advertisements (`accept_ra`). |
| Subnet router | A Tailscale device that routes traffic to a specific private network (such as a home or office LAN) rather than all public internet traffic. |
| Tailnet | Your private Tailscale mesh network of authenticated devices. |
| UDP GRO (Generic Receive Offload) | An optional Linux network interface optimization that can improve UDP/WireGuard forwarding throughput on supported NICs with kernel 6.2+. |
| VCN / Security List | Oracle Cloud's Virtual Cloud Network and stateless/stateful cloud-layer firewall rules. |

## 21. References

Verify current official documentation before applying commands. This guide summarizes documented behavior and adds operational safety advice; it is not endorsed by any listed vendor.

- Tailscale: [Exit nodes](https://tailscale.com/docs/features/exit-nodes), [Configure an exit node](https://tailscale.com/docs/features/exit-nodes/configure), [Use an exit node](https://tailscale.com/docs/features/exit-nodes/use), [Troubleshoot exit nodes](https://tailscale.com/docs/features/exit-nodes/troubleshooting), [Install on Linux](https://tailscale.com/docs/install/linux), [Downloads](https://tailscale.com/download), [CLI reference](https://tailscale.com/docs/reference/tailscale-cli), [Firewall ports](https://tailscale.com/docs/reference/faq/firewall-ports), [DNS in Tailscale](https://tailscale.com/docs/reference/dns-in-tailscale), [VPN On Demand](https://tailscale.com/docs/features/client/ios-vpn-on-demand), [Key expiry](https://tailscale.com/docs/features/access-control/key-expiry).
- Cloud providers: [OCI Always Free](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm), [OCI Create an instance](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/launchinginstance.htm), [OCI Connect to a Linux instance](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/connect-to-linux-instance.htm), [OCI Budgets](https://docs.oracle.com/en-us/iaas/Content/Billing/Concepts/budgetsoverview.htm), [Hetzner Cloud Firewalls](https://docs.hetzner.com/cloud/firewalls/overview/), [DigitalOcean Cloud Firewalls](https://docs.digitalocean.com/products/networking/firewalls/), [Vultr Firewall Groups](https://docs.vultr.com/products/network/firewall-groups), [Akamai / Linode Cloud Firewalls](https://techdocs.akamai.com/cloud-computing/docs/getting-started-with-cloud-firewalls).
- Ubuntu and OpenSSH: [Ubuntu network firewall security](https://ubuntu.com/server/docs/how-to/security/firewalls/), [Unnecessarily open ports](https://documentation.ubuntu.com/security/common-mistakes/unnecessarily-open-ports/), [Ubuntu OpenSSH Server](https://ubuntu.com/server/docs/how-to/security/openssh-server/), `man sshd_config`.
- Diagnostics: [IPinfo](https://ipinfo.io/), [DNS Leak Test](https://www.dnsleaktest.com/), [BrowserLeaks WebRTC](https://browserleaks.com/webrtc). Using these third-party services sends your observed public connection details to their operators.

## License

This guide and its original illustrations are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE). Third-party software and trademarks retain their respective owners' rights.
