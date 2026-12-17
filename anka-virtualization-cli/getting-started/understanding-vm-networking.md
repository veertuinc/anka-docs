---
title: "Understanding VM Networking"
linkTitle: "Understanding VM Networking"
weight: 5
date: 2017-01-20
description: >
  VM network modes, and the proxy for CLI HTTP requests
---

## Proxy for CLI requests

The `anka` CLI on the host can send HTTP through the macOS system proxy or through the `http_proxy`, `https_proxy`, and `no_proxy` environment variables. VM network traffic uses the VM network mode described later on this page.

These requests use the proxy:

- Registry HTTP, including `anka pull`, `anka push`, the OCI registry API, and the registry handshake.
- An HTTP or HTTPS installer download during `anka create`.
- The tools feed download during `anka create`.
- The license key lookup from `anka license show -k`.

Anka 3.10.0 and later read the macOS system proxy for the request URL. When that proxy is enabled and the host is not in the system proxy exception list, the CLI uses it. `http_proxy`, `https_proxy`, and `no_proxy` apply when the system proxy is off for that URL. A host in the system proxy exception list also falls through to those variables.

### Environment variables

Set these variables for the user that runs `anka`. Set both `http_proxy` and `https_proxy`. If you set only one of them, `anka license activate` uses that value for HTTP and HTTPS.

| Variable | Purpose |
| --- | --- |
| `http_proxy`, `HTTP_PROXY` | Proxy URL for HTTP |
| `https_proxy`, `HTTPS_PROXY` | Proxy URL for HTTPS |
| `no_proxy`, `NO_PROXY` | Hosts that connect directly |

`no_proxy` is a comma-separated list. An entry can be `*`, a host name, a domain suffix, or an IPv4 or IPv6 address with a CIDR mask. `*` matches every host. A domain suffix starts with `.`, for example `.example.com`.

```shell
export http_proxy=http://192.0.2.10:8080
export https_proxy=http://192.0.2.10:8080
export no_proxy=localhost,127.0.0.1,.example.com
```

`sudo` drops these variables. Activate a license with `sudo -E anka license activate {LICENSE}` so the variables reach Anka. See [Activating your License]({{< relref "anka-virtualization-cli/getting-started/activating-your-anka-license.md" >}}).

### macOS system proxy

The system proxy can be any of these types:

- HTTP
- HTTPS
- SOCKS
- A Proxy Auto-Configuration (PAC) URL. Anka downloads the PAC script and uses the proxy that the script returns.

An entry in the system proxy exception list can be `*`, a host name, a domain suffix, or an IPv4 or IPv6 address with a CIDR mask. A domain suffix starts with `.` or `*.`, for example `.example.com` or `*.example.com`.

{{< hint info >}}
During `anka create`, this proxy applies to the installer download and the tools feed download on the host. The VM still needs its own network for macOS setup. To create a VM with VM networking off, set `ANKA_NETWORK_DISCONNECTED=true`. See [VM creation is stuck or failing]({{< relref "anka-virtualization-cli/troubleshooting/cli/anka-create-stuck-or-failing.md" >}}).
{{< /hint >}}

---

## Prerequisites

1. [You've installed the Anka Virtualization package]({{< relref "anka-virtualization-cli/getting-started/installing-the-anka-virtualization-package.md" >}})
2. [You've created your first VM Template]({{< relref "anka-virtualization-cli/getting-started/creating-vms/_index.md" >}})
3. [You grasp how to modify VM settings (like `network`)]({{< relref "anka-virtualization-cli/getting-started/modifying-your-vm.md" >}})

---

## The Basics

By default Anka VMs use a `shared` networking configuration with the host. This uses a combination of NAT with a local DHCP server provided by macOS, but adds a custom layer that we have more control over.

### Checking network configuration for VMs

#### Stopped VM

```shell
❯ anka show 12.6 network
+------------+------------+
| mode       | shared     |
+------------+------------+
| controller | virtio-net |
+------------+------------+
```

#### Running VM

Every time you start/resume a VM it will be assigned an IP (may take a few seconds for the VM to boot and assign):

```shell
❯ anka show 12.6
+---------+--------------------------------------+
| uuid    | 1948dd37-e8ea-43b3-972f-b91860329eab |
+---------+--------------------------------------+
| name    | 12.6                                 |
+---------+--------------------------------------+
| created | Oct 12 17:14:31 2022                 |
+---------+--------------------------------------+
| vcpu    | 5                                    |
+---------+--------------------------------------+
| ram     | 6G                                   |
+---------+--------------------------------------+
| display | 1024x768 vnc://192.168.64.6:5900     |
+---------+--------------------------------------+
| disk    | 200GiB (17.20GiB on disk)            |
+---------+--------------------------------------+
| addons  | 3.1.0.148.6247878                    |
+---------+--------------------------------------+
| network | shared 192.168.64.6                  |
+---------+--------------------------------------+
| status  | running since Oct 14 10:28:54 2022   |
+---------+--------------------------------------+

❯ anka show 12.6 network
+------------+-------------------+
| mode       | shared            |
+------------+-------------------+
| controller | virtio-net        |
+------------+-------------------+
| ip         | 192.168.64.6      |
+------------+-------------------+
| mac        | ae:86:1c:97:a5:8a |
+------------+-------------------+
```

### Types of networking available

{{< hint info >}}
These are set using [`anka modify`]({{< relref "anka-virtualization-cli/getting-started/modifying-your-vm.md" >}}). Please review the previous section to understand how modifying a VM works.
{{< /hint >}}

{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/network/_extra.md" >}}

{{< hint warning >}}
If `anka show` does not display an IP, networking has either:
1. Not fully started (give it a few more seconds).
2. Networking cannot start due to some sort of host firewall or policy.
{{< /hint >}}

{{< hint info >}}
Within the VM, you can find an IP assigned for the host which can be used to ssh or transfer files out. To determine which IP is assigned to the host, execute `ipconfig getoption en0 server_identifier` (typically `192.168.64.1` for **shared** network mode and `192.168.128.1` for **host** network mode).
{{< /hint >}}

### VLAN

When you need a bridged VM on a specific VLAN, set bridge mode, the host interface, and the VLAN ID together:

```shell
anka modify {VM} network --mode bridge --bridge en0 --vlan 100
```

Replace `en0` with the host interface that carries the VLAN, and `100` with your VLAN ID. Use `--vlan 0` to remove the VLAN assignment.

If the target VLAN is not the default VLAN for that bridge interface, the host Ethernet adapter or switch must support 802.1Q-tagged frames.

{{< hint info >}}
With Anka Build Cloud, you can pass [`vlan_tag`]({{< relref "anka-build-cloud/working-with-controller-and-API.md#start-vm-instances" >}}) when starting an instance. The Controller then runs the same `anka modify … network --vlan` on the node. The Template must be stopped and already use `bridge` networking.
{{< /hint >}}

---

### MAC Addresses

Anka will dynamically assign MAC addresses to your VM. You can assign a fixed MAC Addresses with the `anka modify {VM} network --mac {mac address}`.

Starting in Anka 3.4.2, you can assign a fixed MAC Addresses and use shared networking to run multiple VMs with the same MAC address. We will handle the dynamic IP assignment for each VM and not let DHCP try to assign the same IP to multiple VMs. This allows you to run licensed software that's fixed to a specific MAC inside of VMs and not have them conflict with each other.

{{< hint warning >}}
Be aware that if you clone your VM Template with a specific MAC, both VMs cannot run at the same time.
{{< /hint >}}


{{< hint warning >}}
When using bridged networking mode for your VM, dynamic MAC Addresses are not guaranteed to be unique, though, reuse/collision is extremely unlikely. We do our best to prevent this with our randomization logic.
{{< /hint >}}

### Default NAT Subnet

VMs are created using the default NAT subnet which can be found with `sudo defaults read /Library/Preferences/SystemConfiguration/com.apple.vmnet.plist Shared_Net_Address`.

To change this, you can use `sudo defaults write /Library/Preferences/SystemConfiguration/com.apple.vmnet.plist Shared_Net_Address -string 192.168.80.1`. Changing the `Shared_Net_Mask` is also available with the same modification to the plist.

### DHCP Lease Time

MacOS sets the DHCP timeout to 86,400 seconds (one day) by default. We reuse these leases, which means you will not run out after ~253 VMs in a day. From our testing, Anka's VM networking is much more stable because of this, and not subject to sudden network reconnections and failed tests when the leases timeout. You can check the amount of leases available with `cat /var/db/dhcpd_leases`.

<!-- In order to change this default TTL, you can use `sudo defaults write /Library/Preferences/SystemConfiguration/com.apple.InternetSharing.default.plist bootpd -dict DHCPLeaseTimeSecs -int 1200` (1200 = 20 minutes). -->

### Network Packet Checksum Calculation

Anka can calculate the network packet checksum in the VM or the host. The default is to calculate in the VM (`anka config rx_cksum 0`). This is faster and more reliable, but can cause issues with certain networking setups. You can change this with `anka config rx_cksum 1`. However, this will come with a performance penalty which varies by host. It requires VMs to be restarted to take effect.

---

## Security

We find that many users are interested in VM to VM isolation, VM to Host isolation, and ARP Spoofing prevention. Most macOS virtualization tools on the market do not support network security outside of the defaults Apple provides. We've included features to protect from all three in Anka for both Intel and ARM/Silicon.

### IP Filtering

{{< include file="_partials/anka-virtualization-cli/advanced-security-features/ip-filtering.md" >}}

### VM to VM isolation

This requires using IP Filtering features available for `shared` networking mode. To prevent VM to VM communication, you will use `block local`.

### VM to Host isolation

This requires using IP Filtering features available for `shared` networking mode. To prevent VM to Host communication, you will use `block local`.

### ARP Spoofing Prevention

ARP Spoofing is prevented by default for all networking modes except for `nat`.

{{< hint info >}}
ARP Isolation is not blocked however. You can run `sudo arp -a` for example and see the other VMs running on the host and their MAC and IP. You can prevent this with `network --no-local`, but keep in mind this also disables VM to Host and VM to VM communication.
{{< /hint >}}

---

## FAQs

- Should your Firewall software be blocking VM networking, you need to whitelist the `/Library/Application\ Support/Veertu/Anka/bin/headless.app` (3.x), `/Library/Application\ Support/Veertu/Anka/bin/ankahv.app`, and `/Applications/Anka.app`.

## What's next?

- [Activating your Anka License]({{< relref "anka-virtualization-cli/getting-started/activating-your-anka-license.md" >}})
- [Anka Command-Line Reference]({{< relref "anka-virtualization-cli/command-line-reference.md" >}})
