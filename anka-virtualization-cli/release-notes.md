---
date: 2018-03-06
title: "Release Notes (CLI)"
linkTitle: "Release Notes"
weight: 100
---

{{< hint warning >}}
Not all plugins are maintained by Veertu Inc developers. You might not see them listed here.
{{< /hint >}}

## Current Version

### 3.10.3 - December 16th, 2026

{{< hint warning >}}

ARM/Silicon specific issues:

- There is an issue where connecting to the VM over port forwarding for the first time will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple. 
- Nested virtualization is not functional inside of VMs yet.
- USB passthrough does not support iPhones or other devices with isochronous endpoints, such as most webcams and audio devices. Some Android devices disconnect and connect again approximately one time each second. We reported this to Apple as FB25252156. See [USB Passthrough for Silicon]({{< relref "whats-new/anka-3.10.0/index.md#usb-passthrough-for-silicon" >}}).
- **Breaking change — upgrade your Cloud Controller before you upgrade the CLI.** The default Cloud Agent that comes with this version is **1.50.0**. Your Cloud Controller must be **1.50.0 or later**. An older Controller does not work with this Agent. Install or upgrade the Controller first, then upgrade the CLI.

{{< /hint >}}

- **NOTE: Addons upgrade is not required.**
- **MAJOR UPDATE / BREAKING CHANGE**: Existing licenses will continue to work, however, you will need to obtain a new license from our team to activate on new or renew existing machines. We will be reaching out to all customers to assist with this.
- **New Feature:** [Read-only host directory mounts.]({{< relref "whats-new/anka-3.10.3/index.md#read-only-host-directory-mounts" >}}) Use this to mount a host app, such as Xcode, so the VM can open it and cannot change it. Commands: `anka mount --ro`, `anka modify mount --ro`, and `anka start --mount-ro`.
- **Improvement:** `anka push vm:tag` reads the tag from the VM argument. You can omit `--tag` when the tag is written after the colon. For example, `anka push myvm:v1`.
- **Improvement:** Registry commands infer OCI from the image name. A name with a repository prefix (`prefix/name`) uses OCI, so you can omit `--oci-version`. A URL that contains `/v2`, or an `oci://` URL, also uses OCI.
- **Improvement:** Set `ANKA_STOP_GRACEFUL_ONLY=1` and a finite `ANKA_OPERATIONS_TIMEOUT`. If `anka stop` times out or cannot reach the VM, it leaves the VM running or terminating and does not force-stop it.
- **Bug Fix:** `anka start` crashed when a configured mount host folder did not exist. It now exits with an error that names the missing folder.
- **Bug Fix:** A graphics problem on macOS 27.3 blocked `anka create` and `anka view`.
- **Bug Fix:** `anka pull --thin` failed while downloading a large OCI layer. The import process exited, and the pull ended with `Broken pipe`.
- **Bug Fix:** Hiding `failed to map volume block` log lines since they are not real errors.

## Previous Versions

### 3.10.2 - November 17th, 2026

{{< hint warning >}}

ARM/Silicon specific issues:

- There is an issue where connecting to the VM over port forwarding for the first time will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple. 
- Nested virtualization is not functional inside of VMs yet.
- USB passthrough does not support iPhones or other devices with isochronous endpoints, such as most webcams and audio devices. Some Android devices disconnect and connect again approximately one time each second. We reported this to Apple as FB25252156. See [USB Passthrough for Silicon]({{< relref "whats-new/anka-3.10.0/index.md#usb-passthrough-for-silicon" >}}).
- **Breaking change — upgrade your Cloud Controller before you upgrade the CLI.** The default Cloud Agent that comes with this version is **1.50.0**. Your Cloud Controller must be **1.50.0 or later**. An older Controller does not work with this Agent. Install or upgrade the Controller first, then upgrade the CLI.

{{< /hint >}}

- [Download Anka-3.10.2.225.pkg](https://downloads.veertu.com/anka/Anka-3.10.2.225.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.10.2.225_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.10.2.225_SHA256SUMS.sig)
- **NOTE: Addons upgrade is not required.**
- **Bug Fix:** Anka create would crash when using Anka Develop license.
- **Bug Fix:** `anka --machine-readable create` didn't show the json output with progress.

### 3.10.1 - November 16th, 2026

{{< hint warning >}}

ARM/Silicon specific issues:

- There is an issue where connecting to the VM over port forwarding for the first time will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple. 
- Nested virtualization is not functional inside of VMs yet.
- USB passthrough does not support iPhones or other devices with isochronous endpoints, such as most webcams and audio devices. Some Android devices disconnect and connect again approximately one time each second. We reported this to Apple as FB25252156. See [USB Passthrough for Silicon]({{< relref "whats-new/anka-3.10.0/index.md#usb-passthrough-for-silicon" >}}).

{{< /hint >}}
- [Download Anka-3.10.1.224.pkg](https://downloads.veertu.com/anka/Anka-3.10.1.224.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.10.1.224_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.10.1.224_SHA256SUMS.sig)
- **NOTE: Addons upgrade is not required.**

- **Breaking change — upgrade your Cloud Controller before you upgrade the CLI.** The default Cloud Agent that comes with this version is **1.50.0**. Your Cloud Controller must be **1.50.0 or later**. An older Controller does not work with this Agent. Install or upgrade the Controller first, then upgrade the CLI.
- **Bug Fix:** The bundled Cloud Agent is now 1.50.0. This fixes panics on M4 and M5 hosts.
- **Bug Fix:** Regular (untagged) bridged networking could fail because receive used the software VLAN path even when no VLAN ID was set.

### 3.10.0 - October 9th, 2026

{{< hint warning >}}

ARM/Silicon specific issues:

- There is an issue where connecting to the VM over port forwarding for the first time will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple. 
- Nested virtualization is not functional inside of VMs yet.
- USB passthrough does not support iPhones or other devices with isochronous endpoints, such as most webcams and audio devices. Some Android devices disconnect and connect again approximately one time each second. We reported this to Apple as FB25252156. See [USB Passthrough for Silicon]({{< relref "whats-new/anka-3.10.0/index.md#usb-passthrough-for-silicon" >}}).

{{< /hint >}}

- [Download Anka-3.10.0.223.pkg](https://downloads.veertu.com/anka/Anka-3.10.0.223.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.10.0.223_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.10.0.223_SHA256SUMS.sig)
- **Important: The default Cloud Agent that comes with this version is 1.47.0. You must be on that or a newer version of the Cloud Controller to be able to use this version of the CLI.**
- **New Feature:** [USB Passthrough for Silicon.]({{< relref "whats-new/anka-3.10.0/index.md#usb-passthrough-for-silicon" >}})
- **New Feature:** [`anka create` reuses a macOS build without needing an IPSW.]({{< relref "whats-new/anka-3.10.0/index.md#anka-create-reuses-a-macos-build-without-needing-an-ipsw" >}})
- **New Feature:** [Thin OCI tags]({{< relref "whats-new/anka-3.10.0/index.md#supporting-oci-container-registry-protocol" >}}) (Portable Thin Tags in marketing). A thin tag holds only file layers—a standard OCI filesystem layer. A thin tag from one VM can be pulled onto another VM. Pull, push, export, import, whiteouts, and Ankafile builds are described in that section.
- **Bug Fix:** Anka CLI labels adding `)` to end of string.
- **Bug Fix:** Bridged VLAN return traffic now reaches the guest when the host interface removes the 802.1Q tag in hardware.
- **Bug Fix:** `anka export` failed for every local VM with `config export failed: No such file or directory`.
- **Improvement:** [The CLI uses the macOS system proxy, including PAC, and `http_proxy`, `https_proxy`, and `no_proxy`.]({{< relref "anka-virtualization-cli/getting-started/understanding-vm-networking.md#proxy-for-cli-requests" >}}) This applies to registry HTTP, installer and tools-feed downloads during `anka create`, and `anka license show -k`.
- **Improvement:** Add support for counting Super cores in the core count.
- **Deprecation:** `add disk` command is set for removal in future releases.
- **Bug Fix:** During anka push, the Registry may temporarily block while writing uploaded data to storage, especially when using NFS. When the Anka CLI request times out, the Registry should stop processing the abandoned upload as soon as the current storage operation unblocks.

### 3.9.3 (3.9.3.218) - September 21st, 2026

- [Download Anka-3.9.3.219.pkg](https://downloads.veertu.com/anka/Anka-3.9.3.219.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.9.3.219_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.9.3.219_SHA256SUMS.sig)
- **NOTE: Addons upgrade is not required.**
- **Bug Fix:** Intel only: Labels were not passing through to the VM and showing under nc -U /var/run/anka.
- **Improvement:** Support for VM creation on MacOS 27 host OS.

### 3.9.2 (3.9.2.218) - September 15th, 2026

- [Download Anka-3.9.2.218.pkg](https://downloads.veertu.com/anka/Anka-3.9.2.218.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.9.2.218_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.9.2.218_SHA256SUMS.sig)
- **NOTE: Addons upgrade is not required.**
- **Bug Fix:** Quick emergency release for EC2 performance issues. To use the fix, please run `anka config block_nocache 2 && sudo anka config block_nocache 2` and build the config into your AMIs. We include it automatically in our latest AMIs.

### 3.9.2 (3.9.2.217) - July 20th, 2026

{{< hint warning >}}

ARM/Silicon specific issues:

- There is an issue where connecting to the VM over port forwarding for the first time will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple. 
- Nested virtualization is not functional inside of VMs yet.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.9.2.217.pkg](https://downloads.veertu.com/anka/Anka-3.9.2.217.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.9.2.217_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.9.2.217_SHA256SUMS.sig)
- **NOTE: Addons upgrade is not required.**
- **NOTE: This version is only compatible with Anka Build Cloud 1.47.0 or later.**
- **Bug Fix:** OCI Support for Google Artifact Registry is now functional.
- **Bug Fix:** On certain 2TB drives, anka pull would cause the host machine to panic.
- **Bug Fix:** [intel] Percentage for pulling would always show 100%.
- **Bug Fix:** Pushing a large template to Dockerhub would fail at the end.
- **Bug Fix:** Pulling could throw `probably corrupted ANK file detected: No message available on STREAM`
- **Improvement:** Pulling speed has improved significantly in this release, even from the 3.9.1 release's existing optimizations.

### 3.9.1 (3.9.1.216) - June 10th, 2026

{{< hint warning >}}

ARM/Silicon specific issues:

- There is an issue where connecting to the VM over port forwarding for the first time will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple. 
- Nested virtualization is not functional inside of VMs yet.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.9.1.216.pkg](https://downloads.veertu.com/anka/Anka-3.9.1.216.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.9.1.216_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.9.1.216_SHA256SUMS.sig)
- **NOTE: Addons upgrade is not required.**
- **NOTE: This version is only compatible with Anka Build Cloud 1.47.0 or later.**
- **Bug Fix:** anka-select -l was locking up if the Spotlight index was not yet populated.
- **Bug Fix:** `ANKA_START_MODE=2 anka start -v` was not allowing start in recovery mode.
- **Bug Fix:** Removed log spam for `failed to send 64 packets to nic 0: No buffer space available`.
- **Improvement:** Anka registry commands now use /registry/v2 API endpoints.
- **Improvement:** LOG_LEVEL for anka was defaulting to debug. It now defaults to 20/INFO.
- **Improvement:** Several commands were doing garbage collection before they finished running. This slowed them down, sometimes significantly. We now perform GC in the background instead to avoid this. Command such as `anka delete` and even `anka push/pull` are now considerably faster.
- **Improvement:** Optimizations around `anka pull` show massive performance improvements compared to 3.9.0.

### 3.9.0 (3.9.0.214) - May 4th, 2026

{{< hint warning >}}

ARM/Silicon specific issues:

- There is an issue where connecting to the VM over port forwarding for the first time will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple. 
- Nested virtualization is not functional inside of VMs yet.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.9.0.214.pkg](https://downloads.veertu.com/anka/Anka-3.9.0.215.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.9.0.215_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.9.0.215_SHA256SUMS.sig)
- **NOTE: Addons upgrade is not required.**
- **NOTE: This version is only compatible with Anka Build Cloud 1.47.0 or later.**
- **Bug Fix:** [intel only] suspending was maintaining the .ank instead of using the new .img format.
- **Bug Fix:** [intel only] No space in receive queues fixed
- **Deprecation:** [intel only] On pull, VMs that are suspended are stopped now no matter what (no longer pulling state files).
- **Bug Fix:** `anka registry set` now supports authentication credentials.
- **Improvement:** Pulling VMs now does conversion at the same time as downloading, speeding up the pull time significantly.
- **Improvement:** Errors now recommend the user use `anka log` to get more detailed logs.
- **Improvement:** `anka registry list-repos` is now `anka registry --list`
- **New Feature:** [Ability to mount host directories inside of the VM.]({{< relref "whats-new/anka-3.9.0/index.md#ability-to-mount-host-directories-inside-of-the-vm" >}})
- **New Feature:** [OCI Registry Support.]({{< relref "whats-new/anka-3.9.0/index.md#oci-registry-support" >}}) Note that OCI is not currently compatible with the Anka Controller/Build Cloud. We will be adding support for this in a future release.

### 3.8.6 (3.8.6.212) - March 31st, 2026

{{< hint warning >}}

ARM/Silicon specific issues:

- There is an issue where connecting to the VM over port forwarding for the first time will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple. 
- Nested virtualization is not functional inside of VMs yet.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.8.6.212.pkg](https://downloads.veertu.com/anka/Anka-3.8.6.212.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.8.6.212_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.8.6.212_SHA256SUMS.sig)
- **IMPORTANT:** Once you upgrade to macOS 26 on your hosts, Anka 3.7.4 and older will no longer work. Please avoid upgrading to macOS 26 host OS version in production environments until you thoroughly test your existing templates and all necessary features for your team in staging and confirm they work.
- **NOTE: Addons upgrade is not required.**
- **NOTE: This version is only compatible with Anka Build Cloud 1.47.0 or later.**
- **Bug Fix:** Duplicate port forwarding rules were allowed.
- **Bug Fix:** Prevented `failed to load the update catalog: Error Domain=NSCocoaErrorDomain Code=256 "The file “versions.json” couldn’t be opened."` error.
- **Bug Fix:** Click script IF statement interpreted improperly: `if "Try Again" ("Continue")` would be true if it actually was false.
- **Bug Fix:** [Intel ONLY] ankahv SIGSEGV crash in iface_write during VM teardown.
- **Bug Fix:** Uninstaller with `-a` wasn't removing the VM directories.
- **Improvement:** [Intel ONLY] Exposed `anka config rx_cksum` which allows for changing the location of the network packet checksum calculation. Defaults to 0, which calulates in the VM. 1 calculates in the host, but comes with a performance penalty which varies by host.

### 3.8.5 (3.8.5.211) - March 5th, 2026

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.x Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple. 
- Nested virtualization is not functional inside of VMs yet.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **IMPORTANT:** Once you upgrade to macOS 26 on your hosts, Anka 3.7.4 and older will no longer work. Please avoid upgrading to macOS 26 host OS version in production environments until you thoroughly test your existing templates and all necessary features for your team in staging and confirm they work.
- [Download Anka-3.8.5.211.pkg](https://downloads.veertu.com/anka/Anka-3.8.5.211.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.8.5.211_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.8.5.211_SHA256SUMS.sig)
- **NOTE: Addons upgrade is not required.**
- **NOTE: This version is only compatible with Anka Build Cloud 1.47.0 or later.**
- **Bug Fix:** Intel: 3.8.x unable to run 2.5.7 created VMs
- **Bug Fix:** DHCP renew fails inside VM and connectivity breaks
- **Improvement:** Improved `--no-local`: By default we were blocking bonjour announcements from VMs to the host. This is now allowed by default (how macOS does it by default). Only enabling `--no-local` will block the multicast traffic now. Finally, we also added blocking of IPv6.
- **Improvement:** `cli2srv: 16: connection error: Bad file descriptor` log spam removed.

### 3.8.4 (3.8.4.210) - November 20th, 2025

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.x Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple. 
- Nested virtualization is not functional inside of VMs yet.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **IMPORTANT:** Once you upgrade to macOS 26 on your hosts, Anka 3.7.4 and older will no longer work. Please avoid upgrading to macOS 26 host OS version in production environments until you thoroughly test your existing templates and all necessary features for your team in staging and confirm they work.
- [Download Anka-3.8.4.210.pkg](https://downloads.veertu.com/anka/Anka-3.8.4.210.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.8.4.210_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.8.4.210_SHA256SUMS.sig)
- **NOTE: Addons upgrade is not required.**
- **NOTE: This version is only compatible with Anka Build Cloud 1.47.0 or later.**
- **Bug Fix:** Ability to set same MAC for two VMs, but get separate IPs/networking was not working.
- **Improvement:** Cut down on debug logging.

### 3.8.3 (3.8.3.209) - October 27th, 2025

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.x Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple. 
- Nested virtualization is not functional inside of VMs yet.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **IMPORTANT:** Once you upgrade to macOS 26 on your hosts, Anka 3.7.4 and older will no longer work. Please avoid upgrading to macOS 26 host OS version in production environments until you thoroughly test your existing templates and all necessary features for your team in staging and confirm they work.
- [Download Anka-3.8.3.209.pkg](https://downloads.veertu.com/anka/Anka-3.8.3.209.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.8.3.209_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.8.3.209_SHA256SUMS.sig)
- **NOTE: Addons upgrade is not required.**
- **NOTE: This version is only compatible with Anka Build Cloud 1.47.0 or later.**
- **Bug Fix:** Logs are growing too large.
- **Bug Fix:** Use of the scroll wheel in `anka view` was not working.

### 3.8.2 (3.8.2.208) - October 14th, 2025

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.x Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple. 
- Nested virtualization is not functional inside of VMs yet.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **IMPORTANT:** Once you upgrade to macOS 26 on your hosts, Anka 3.7.4 and older will no longer work. Please avoid upgrading to macOS 26 host OS version in production environments until you thoroughly test your existing templates and all necessary features for your team in staging and confirm they work.
- [Download Anka-3.8.2.208.pkg](https://downloads.veertu.com/anka/Anka-3.8.2.208.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.8.2.208_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.8.2.208_SHA256SUMS.sig)
- **NOTE: Addons upgrade is not required.**
- **NOTE: This version is only compatible with Anka Build Cloud 1.47.0 or later.**
- **Bug Fix:** [Intel ONLY] Enabling PG for 15.x and 26.x VMs was showing a black screen when opening the anka viewer (`anka view`).
- **Bug Fix:** Use of the scroll wheel in `anka view` was not working.
- **Improvement:** [ARM ONLY] `anka create --list` now shows an exhaustive list of all versions available from Apple.
- **Improvement:** `ANKA_NETWORK_DISCONNECTED=true` is now available for users currently using `ANKA_NETWORK_MODE=disconnected`, allowing them to disable networking ONLY for the creation, and not have to modify the VM after creation to re-enable shared networking.

### 3.8.1 (3.8.1.207) - September 22nd, 2025

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.x Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple.
- Nested virtualization is not functional inside of VMs yet.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **IMPORTANT:** Once you upgrade to macOS 26 on your hosts, Anka 3.7.4 and older will no longer work. Please avoid upgrading to macOS 26 host OS version in production environments until you thoroughly test your existing templates and all necessary features for your team in staging and confirm they work.
- [Download Anka-3.8.1.207.pkg](https://downloads.veertu.com/anka/Anka-3.8.1.207.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.8.1.207_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.8.1.207_SHA256SUMS.sig)
- **NOTE: Addons upgrade is not required.**
- **NOTE: This version is only compatible with Anka Build Cloud 1.47.0 or later.**
- **Bug Fix:** VM networking on Intel hardware was not working.
- **Bug Fix:** `anka import` streaming was not working and failed with exit code 1.
- **Improvement:** Default minimum RAM for creation is now 8GB.

### 3.8.0 (3.8.0.206) - September 16th, 2025

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.x Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple.
- Nested virtualization is not functional inside of VMs yet.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **IMPORTANT:** This version does not support INTEL hardware. Please use 3.8.1 instead.
- **IMPORTANT:** Once you upgrade to macOS 26 on your hosts, Anka 3.7.4 and older will no longer work. Please avoid upgrading to macOS 26 host OS version in production environments until you thoroughly test your existing templates and all necessary features for your team in staging and confirm they work.
- [Download Anka-3.8.0.206.pkg](https://downloads.veertu.com/anka/Anka-3.8.0.206.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.8.0.206_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.8.0.206_SHA256SUMS.sig)
- **NOTE: Addons upgrade is not required.**
- **NOTE: This version is only compatible with Anka Build Cloud 1.47.0 or later.**
- **Bug Fix:** When double clicking a VM in the Anka App, it would allow opening the viewer multiple times.
- **Bug Fix:** Click scripts from feed couldn't override newer ones from pkg.
- **Bug Fix:** Permanent licenses are sending a renewal request every day.
- **Bug Fix:** Using `ANKA_NETWORK_MODE=disconnected` with a corporate network for `anka create` will fail with `failed to wait "Mac Account": Operation timed out`.
- **Bug Fix:** Anka viewer unable to function less the VM is started with `anka start -v`.
- **Bug Fix:** VM fails to start if network --filter is assigned.
- **Bug Fix:** `anka view`'s Live Resize was not working. It is now functional again on ARM.
- **Improvement:** [Labels for the VM Template & Tag are now available inside of the VM through `nc -U /var/run/anka`]({{< relref "whats-new/anka-3.8.0/index.md#labels-for-the-vm-template--tag-are-now-available-inside-of-the-vm" >}}).
- **Improvement:** Support for creation on macOS 26 host OS.
- **Improvement:** [Configurable IO buffer size for `anka push`]({{< relref "whats-new/anka-3.8.0/index.md#configurable-io-buffer-size-for-anka-push" >}}).
- **Improvement:** [New `anka log` command for troubleshooting]({{< relref "whats-new/anka-3.8.0/index.md#new-anka-log-command" >}}).

### 3.7.4 (3.7.4.205) - August 12th, 2025

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.x Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple.
- Nested virtualization is not functional inside of VMs yet.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.7.4.205.pkg](https://downloads.veertu.com/anka/Anka-3.7.4.205.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.7.4.205_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.7.4.205_SHA256SUMS.sig)
- **NOTE: Addons upgrade is not required.**
- **NOTE: This version is only compatible with Anka Build Cloud 1.47.0 or later.**
- **Bug Fix:** When a pull fails, the VM is not properly cleaned up and subsequent pulls would fail.
- **Bug Fix:** Click scripts were upgrading every time creation was run.
- **Improvement:** Optimization for anka pull, making less network calls.

### 3.7.3 (3.7.3.204) - July 7th, 2025

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.x Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple.
- Nested virtualization is not functional inside of VMs yet.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.7.3.204.pkg](https://downloads.veertu.com/anka/Anka-3.7.3.204.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.7.3.204_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.7.3.204_SHA256SUMS.sig)
- **NOTE: Addons upgrade is not required.**
- **NOTE: This version is only compatible with Anka Build Cloud 1.47.0 or later.**
- **Bug Fix:** Second template pull post-failure is immediately successful, yet fails trying to start the VM.

### 3.7.2 (3.7.2.203) - May 14th, 2025

{{< hint info >}}
Addons upgrade is not required.
{{< /hint >}}

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.0 Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple.
- Nested virtualization is not functional inside of VMs yet.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.7.2.203.pkg](https://downloads.veertu.com/anka/Anka-3.7.2.203.pkg) | [SHA256SUMS](https://downloads.veertu.com/anka/Anka-3.7.2.203_SHA256SUMS) | [SHA256SUMS.sig](https://downloads.veertu.com/anka/Anka-3.7.2.203_SHA256SUMS.sig)
- **IMPORTANT:** This version is only compatible with [Anka Build Cloud 1.47.0]({{< relref "anka-build-cloud/Release Notes/_index.md#1470-1470-4f4a81ff---may-14th-2025" >}}) or later.
- **Bug Fix:** `imgstat` was causing heavy memory usage when there are lots of Templates/Tags on the host.

### 3.7.1 (3.7.1.201) - April 22nd, 2025

{{< hint info >}}
Addons upgrade is not required.
{{< /hint >}}

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.0 Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple.
- Nested virtualization is not functional inside of VMs yet.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.7.1.201.pkg](https://downloads.veertu.com/anka/Anka-3.7.1.201.pkg)
- **Bug Fix:** On EC2 first boot, creation fails with `failed to execute script, status 74`.
- **Bug Fix:** Switching users in the VM causes it to crash.
- **Bug Fix:** `anka registry add` doesn't work with UAK/TAP when specifying `--api-key-string`.
- **Bug Fix:** 15.4 creation was failing.
- **Bug Fix:** `anka export` of a large VM was failing.
- **Bug Fix:** `uninstall.sh` was not "forgetting" packages properly.
- **Bug Fix:** `anka push` hangs indefinitely.


### 3.7.0 (3.7.0.199) - March 12th, 2025

{{< hint info >}}
Addons upgrade is not required.
{{< /hint >}}

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.0 Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple.
- Nested virtualization is not functional inside of VMs yet.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.7.0.199.pkg](https://downloads.veertu.com/anka/Anka-3.7.0.199.pkg)
- **New Feature:** [The `anka create` command's Anka Click Scripts are now updated from a feed url, allowing you to get the latest scripts and macOS support without installing a new Anka CLI version.]({{< relref "whats-new/anka-3.7.0/index.md#anka-click-scripts-feed" >}})
- **New Feature:** [The `anka list` command now supports advanced filtering and output.]({{< relref "whats-new/anka-3.7.0/index.md#advanced-list-filtering-and-output" >}})
- **Improvement:** Intel only: For new creation, pulls, and imports, "plain" image format will be used for the VM, similar to how it works on ARM. This is a major change, and can be disabled using `anka config default_format 0` if you find an issue.
- **Improvement:** Support for 15.4 beta.
- **Improvement:** Dynamically determine minimum disk space required for ipsw in anka create.
- **Bug Fix:** VLAN support has been rewritten to fix various bugs and improve reliability.
- **Bug Fix:** `last_pull` timestamps for all templates were being updated in the registry, without a pull happening. 
- **Bug Fix:** Checksum validation was failing for `anka_image`.
- **Bug Fix:** The `anka create` command was becoming stuck when run under sudo.
- **Bug Fix:** Anka Create was failing with `click: failed to wait "Not Now": Operation timed out` and `click: failed to wait "Close": Operation timed out`, `status 17920`, and `status 19968`.

### 3.6.1 (3.6.1.198) - January 2nd, 2025

{{< hint info >}}
Addons upgrade is not required.
{{< /hint >}}

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.0 Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple.
- Nested virtualization is not functional inside of VMs yet.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.6.1.198.pkg](https://downloads.veertu.com/anka/Anka-3.6.1.198.pkg)
- **Bug Fix:** Anka VM creation was failing when the administrator user was not logged in fully (important for EC2 users).
- **Bug Fix:** Mac Studio models were unable to activate licenses on 3.6.0.
- **Bug Fix:** Anka click script improvement: 15.2 auto-login failing when iCloud login was required.

### 3.6.0 (3.6.0.197) - December 10th, 2024

{{< hint info >}}
Addons upgrade is not required.
{{< /hint >}}

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.0 Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple.
- Nested virtualization is not functional inside of VMs yet.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.6.0.197.pkg](https://downloads.veertu.com/anka/Anka-3.6.0.197.pkg)
- **New Feature:** [You can now install multiple versions of Anka on the same host.]({{< relref "whats-new/anka-3.6.0/index.md#ability-to-install-multiple-versions-of-anka-on-the-same-host" >}})
- **New Feature:** [arm ec2 mac] Support for IMDSv2 on our >= 3.6.0 marketplace AMIs.
- **Improvement:** Support for M4 macbooks running Anka Develop license.
- **Improvement:** [arm] Eliminated `ankanetd`, similar to what we already have done with intel, moving it into the hypervisor for better performance and stability.
- **Improvement:** Support for 15.1.1 in `anka create --list`.
- **Bug Fix:** `anka registry` was not showing push and pull commands.
- **Bug Fix:** Overcommitting RAM was throwing "Bad Address" which is unclear.
- **Bug Fix:** [arm] `anka view` now opens the Viewer window properly.
- **Bug Fix:** `ANKA_NETWORK_MODE=disconnected` was not working. Note: This is useful for Proxy users who cannot get past the macOS setup process due to the internet requirement from Apple. It will create the VM without internet, get past the setup phase that fails, and then you can use `anka modify {vm} network` to enable shared or bridged networking again.
- **Bug Fix:** Changing the language in the VM reverts post-reboot of the VM.
- **Bug Fix:** A flaw in the renewal logic for licensing was preventing renewals from getting a new expiration date.

### 3.5.5 (3.5.5.196) - December 2nd, 2024

{{< hint info >}}
Addons upgrade is not required.
{{< /hint >}}

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.0 Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple.
- Nested virtualization is not functional inside of VMs yet.
- The `anka view` command is partially broken and requires double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.5.5.196.pkg](https://downloads.veertu.com/anka/Anka-3.5.5.196.pkg)
- **New Feature:** `ANKA_NETWORK_MODE=disconnected` is now available for `anka create`.
- **Improvement:** Support for M4 Macbook Pros using the Develop license.
- **Improvement:** `anka create --list` now shows a more complete list of versions on intel.
- **Bug Fix:** `anka create latest` could choose the wrong version if Apple has released a second version of the same version.

### 3.5.4 (3.5.4.195) - November 4th, 2024

{{< hint info >}}
Addons upgrade is not required.
{{< /hint >}}

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.0 Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple.
- Nested virtualization is not functional inside of VMs yet.
- The `anka view` command is partially broken and requires double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.5.4.195.pkg](https://downloads.veertu.com/anka/Anka-3.5.4.195.pkg)
- **Bug Fix:** Minor fix for creation of 15.1 VMs (SIP failure).
- **Improvement:** New logic to handle newer hardware licensing and prevent `Product license key not supported on the current hardware`.

### 3.5.3 (3.5.3.194) - October 24th, 2024

{{< hint info >}}
Addons upgrade is not required.
{{< /hint >}}

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.0 Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple.
- Nested virtualization is not functional inside of VMs yet.
- The `anka view` command is partially broken and requires double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.5.3.194.pkg](https://downloads.veertu.com/anka/Anka-3.5.3.194.pkg)
- **Improvement:** Support for 15.1.
- **Bug Fix:** Missing `hostif` from `anka --machine-readable show {vm} network`.

### 3.5.2 (3.5.2.193) - October 15th, 2024

{{< hint info >}}
Addons upgrade is not required.
{{< /hint >}}

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.0 Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple.
- Nested virtualization is not functional inside of VMs yet.
- The `anka view` command is partially broken and requires double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.5.2.193.pkg](https://downloads.veertu.com/anka/Anka-3.5.2.193.pkg)
- **Improvement/Bug Fix:** (intel only) Nested Virtualization -- qemu, virtualbox, Docker, etc -- is now fully functional regardless of CPUs you assign.
- **Bug Fix:** (intel only) `anka create` would fail to enable autologin on 13.7 VM creation.
- **Bug Fix:** (intel only) `anka create --no-setup` would freeze when creating non-English VMs on non-English Hosts.


### 3.5.1 (3.5.0.192) - October 1st, 2024

{{< hint info >}}
Addons upgrade is not required.
{{< /hint >}}

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.0 Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple.
- Nested virtualization is not functional inside of VMs yet.
- The `anka view` command is partially broken and requires double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.5.1.192.pkg](https://downloads.veertu.com/anka/Anka-3.5.1.192.pkg)
- **Improvement:** Anka Develop now supports Macbook Air.
- **Bug Fix:** SIP disable was broken when creating VMs on EC2. `failed to disable SIP: Operation timed out`
- **Bug Fix:** For `anka create`, autologin enabling was not working on intel.
- **Bug Fix:** Fixed `anka create` support for 10.X macOS and the inability to get networking. Note: Networking on 10.X VMs requires building and installing https://github.com/pmj/virtio-net-osx kext.


### 3.5.0 (3.5.0.191) - September 19th, 2024

{{< hint info >}}
Addons upgrade is not required.
{{< /hint >}}

{{< hint warning >}}

ARM/Silicon specific issues:

- 15.0 Host OS currently has an issue where connecting to the VM over port forwarding for the first time after installing Anka will show a prompt on the host's desktop saying `"Allow ankahv-arm64 to find devices on local networks"`. You will need to manually approve this until a solution is provided by Apple.
- Nested virtualization is not functional inside of VMs yet.
- The `anka view` command is partially broken and requires double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.5.0.191.pkg](https://downloads.veertu.com/anka/Anka-3.5.0.191.pkg)
- **Improvement / Bug Fix:** Major networking improvements for Intel VMs. You'll see network performance match that of the host inside of VMs, as well as more stability for large transfers.
- **Improvement:** On ARM, you can now suspend VMs from the Anka App/UI. Note: Suspending from the CLI/Terminal will still stop the VM when issuing the suspend command due to an inability to move a suspended VM from one host to another (Apple limitation).
- **Bug Fix:** Anka click inside of VM cannot use simple text like ("Allow") to click on buttons.
- **Bug Fix:** Full 15.0 GA `anka create` automation support for intel and arm (note: previous versions >= 3.3.9 already supported running 15.0 VMs).
- **Bug Fix:** Immediately suspending VMs after start on arm would cause a failure.


### 3.4.2 (3.4.2.190) - August 21th, 2024

{{< hint info >}}
Addons upgrade is not required.
{{< /hint >}}

{{< hint warning >}}

ARM/Silicon specific issues:

- Nested virtualization is not functional inside of VMs yet.
- The `anka view` command is partially broken and requires double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.4.2.190.pkg](https://downloads.veertu.com/anka/Anka-3.4.2.190.pkg)
- **Improvement:** When using shared networking with a fixed MAC address, VMs can now use the same MAC address inside and we'll handle obtaining separate IPs dynamically. This'll allow licensing software that's fixed to a specific MAC to function for builds and tests.
- **Bug Fix:** 15.0 beta 5 SIP setup failure when running `anka create`.
- **Bug Fix:** 14.6.1 VNC was not being enabled properly.


### 3.4.1 (3.4.1.189) - August 12th, 2024

{{< hint info >}}
Addons upgrade is not required.
{{< /hint >}}

{{< hint warning >}}

ARM/Silicon specific issues:

- Nested virtualization is not functional inside of VMs yet.
- The `anka view` command is partially broken and requires double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- [Download Anka-3.4.1.189.pkg](https://downloads.veertu.com/anka/Anka-3.4.1.189.pkg)
- **Improvement:** Support for 15.0 betas with anka create.
- **Bug Fix:** Simulators attempting to access the VM's microphone would receive a prompt users and break testing. Audio device usage in VM no longer causes the prompts.

### 3.4.0 (3.4.0.188) - July 15th, 2024

{{< hint info >}}
Addons upgrade is not required.
{{< /hint >}}

{{< hint warning >}}

ARM/Silicon specific issues:

- Nested virtualization is not functional inside of VMs yet.
- The `anka view` command is partially broken and requires double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **New Feature:** iCloud login now works with VM + Host running 15.0 beta2 (or above). [Read more here as it requires you creating a 15.x VM on a 15.x host.](https://developer.apple.com/documentation/virtualization/using_icloud_with_macos_virtual_machines).
- **New Feature:** Anka click scripts now support text targeting/clicking with a simple pattern. For example, if I wanted to click a button with the text OK in it, I'd use: `("OK")`. Read more (here)[https://github.com/veertuinc/anka-click-scripts].
- **New Feature:** Offline licensing is now possible for customers without an internet connection. Contact support for more information.
- **New Feature:** The System Proxy settings are now used, if available, for `anka create` and `anka license activate`.
- **New Feature:** In situations where the registry is down, but your desired Template/Tag is cached on Nodes, you can change `anka config pull_failback` to `1` and it will skip pulling if it already has the Template/Tag. This will only work for Anka CLI users, and not through the Build Cloud Controller & Registry.
- **New Feature:** (Silicon/arm only) We are now including a real "Apple Virtual Sound Device" inside of the VM for users who cannot use the Null Audio Device.
- **New Feature:** You can now stream import VMs using the CLI (`curl uuid.tar | anka import`).
- **Improvement:** Checksumming for `anka pull` -- This feature will prevent `anka pull` from downloading VMs that are corrupt or incomplete.
- **Improvement:** RFB VNC (password-less) is now allowed again for VMs (intel only). To enable, you must first change `[sudo] anka config vnc_nopassword 1` and then ensure the VM Template also has it enabled `anka modify VM display --vnc on`.
- **Bug Fix:** `anka create` failed with 14.5 and 15.x betas.
- **Bug Fix:** `anka registry --insecure add` was not working.
- **Bug Fix:** `10.15.7` setup scripts were failing for `anka create`.
- **Bug Fix:** ARM VMs now show suspended if they are suspended in the Anka.app GUI.
- **Bug Fix:** Suspending a VM can now function even if an IP wasn't assigned.
- **Bug Fix:** Post start, the MAC would lose trailing zeroes.
- **Bug Fix:** A double quote in VNC password breaks anka show (intel only).
- **Bug Fix:** Trying to set experimental nat networking mode was not possible from CLI (`nat: bad network mode`).
- **Bug Fix:** Two VMs get same MAC and IP assigned (intel only).



### 3.3.10 (3.3.10.185) - Apr 17th 2024

{{< hint info >}}
Addons upgrade is not required.
{{< /hint >}}

{{< hint warning >}}

ARM/Silicon specific issues:

- Nested virtualization is not functional inside of VMs yet.
- The `anka view` command is partially broken and requires double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- iCloud/Apple logins will fail inside of the VM. You can still log into your account through Apple's website and download apps through your developer account. Or, transfer them from the host into the VM with `anka cp`.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **New Feature:** `ANKA_DEFAULT_USER_NAME` can be set to change the name used when creating the VM's user.
- **Improvement:** Better error indicating `chunk_size` is not currently supported for `anka export`.
- **Improvement:** MacOS automated setup scripts now work when Siri screen is enabled.
- **Bug Fix:** `anka export` bug would cause `import` to fail with `could not find the VM configuration`.
- **Bug Fix:** Randomly bridge mode users would get the wrong interface attached to the VM (en1 instead of en0).
- **Bug Fix:** Tag names with `+`, like `anka registry revert -t "brew+git+dotnet+commonsetup"`, would throw `anka: 400 Did not find any versions with tag brew git dotnet commonsetup`.

### 3.3.9 (3.3.9.182) - Feb 27th 2024

{{< hint info >}}
Addons upgrade is required for VM Swap feature, but not required.
{{< /hint >}}

{{< hint warning >}}

ARM/Silicon specific issues:

- Nested virtualization is not functional inside of VMs yet.
- The `anka view` command is partially broken and requires double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- iCloud/Apple logins will fail inside of the VM. You can still log into your account through Apple's website and download apps through your developer account. Or, transfer them from the host into the VM with `anka cp`.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **New Feature:** [(ARM ONLY) Ability to set VM swap location to a specific host level location.]({{< relref "whats-new/anka-3.3.9/index.md#ability-to-set-vm-swap-location-to-a-specific-host-level-location" >}})
- **New Feature:** [VM Export and Import v2: Tag support.]({{< relref "whats-new/anka-3.3.9/index.md#export-and-import-v2" >}})
- **Improvement:** Adde `anka config no_local` for setting for all VMs on host.
- **Improvement:** Better error message for licensing/clock drift.
- **Improvement:** Network performance improvements.
- **Bug Fix:** Heavy network activity inside of the VM would cause it to lose network connectivity and never recover.
- **Bug Fix:** Interrupting `anka pull` would orphan a partially downloaded VM and block subsequent pulls.
- **Bug Fix:** VM conversion process would rarely create unbootable VM.
- **Bug Fix:** After setting resolution to exact size of host, trying to full screen would crash Anka.
- **Bug Fix:** Creating VMs from GUI was crashing.
- **Bug Fix:** `ankanetd` was starting post-host-boot andpersisting even when no VMs were running.
- **Bug Fix:** Modifying disk then resizing using disktuil was causing VM to not boot.


### 3.3.8 (3.3.8.178) - Jan 2nd 2024

{{< hint info >}}
Addons upgrading is not required.
{{< /hint >}}

{{< hint warning >}}

ARM/Silicon specific issues:

- Nested virtualization is not functional inside of VMs yet.
- `anka view` is partially broken and require double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- iCloud/Apple logins will fail inside of the VM. You can still log into your account through Apple's website and download apps through your developer account. Or, transfer them from the host into the VM with `anka cp`.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **New Feature:** [Two new CLI options: `anka import` and `anka export` allows you to create an archive for a specific VM so it can be easily moved between hosts.]({{< relref "whats-new/anka-3.3.8/index.md" >}})
- **Improvement:** Support for Apple Silicon M3.
- **Improvement:** Support for more vmnet.framework interfaces in large setups.
- **Improvement:** `.{UUID}.plain.ank` files are now included in the garbage cleanup, optimizing disk space.
- **Improvement:** `Bad address` errors should now show a more accurate error message as to what is wrong.
- **Improvement:** `anka registry --api-key` now supports relative paths.
- **Bug Fix:** Automation for `anka create` can sometimes fail to enable autologin.
- **Bug Fix:** `bytes` field in `check-download-size` response was miscalculated.

### 3.3.7 (3.3.7.173) - Oct 13th 2023

- **Bug Fix:** Anka Create failures for Sonoma OS VMs only on AWS EC2 MAC Instances: `create: failed to execute script, status 74`/`click: error: Operation not permitted`/`click: failed to receive screenshot: Operation not permitted`.

### 3.3.6 (3.3.6.172) - Oct 10th 2023

{{< hint info >}}
- Addons upgrading is not required.
{{< /hint >}}

{{< hint warning >}}

ARM issues:

- Nested virtualization is not functional inside of VMs yet.
- `anka view` is partially broken and require double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- iCloud/Apple logins will fail inside of the VM. You can still log into your account through Apple's website and download apps through your developer account. Or, transfer them from the host into the VM with `anka cp`.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **Improvement:** Support for Sonoma Host OS.
- **Improvement:** Stability / Support for Sonoma VM creation.
- **Improvement:** Pulls from registry will now handle downloads that get interrupted better to avoid `failed to checkout: Input/output error` and other corrupt .ank file problems.
- **Bug Fix:** Preventing rare `maximum number of running instances exceeded` errors when starting VMs.
- **Bug Fix:** Fix for `process early exit status 6`/`failed to connect: No such file or directory`.
- **Bug Fix:** `hypervisor failed with status 256`/`failed to start: No child processes`/`ankanetd` hanging and blocking VM starts.
- **Bug Fix:** `anka delete` would rarely hang.
- **Bug Fix:** `anka clone -c` was not creating a fully unique copy (intel).
- **Bug Fix:** Both `--machine-readable` and `--debug` can be used at the same time. Note: JSON will go to STDOUT while debug to STDERR.
- **Bug Fix:** VMs which lose networking for whatever reason will now change to the proper failed state.
- **Bug Fix:** VM networking would suddenly fail (`ankanetd` would crash) under high CPU conditions with `ankanet: 22: network connection closed`
- **Bug Fix:** VM image chains were growing too large. This should prevent max file descriptor issues. We've also added an increase to the `maxfiles` for the hosts running Anka which should help existing customers with larger chains avoid failures.
- **Bug Fix:** Fixed problems with 10.13 and 10.14 networking running 2.5.6 addons.


### 3.3.5  (retracted; production impacting bugs)

### 3.3.4 (3.3.4.169) - July 26th 2023

{{< hint info >}}
- Addons upgrading is not required but is recommended.
{{< /hint >}}

{{< hint warning >}}

ARM issues:

- Nested virtualization is not functional inside of VMs yet.
- `anka view` is partially broken and require double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- iCloud/Apple logins will fail inside of the VM. You can still log into your account through Apple's website and download apps through your developer account. Or, transfer them from the host into the VM with `anka cp`.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **Bug Fix:** Docker virtualization processes were being counted when determining amount of running VMs.
- **Bug Fix:** Sudden VM networking failures under heavy load (`error 55` and `port_fwd: 25: socket error: Operation timed out`)
- **Bug Fix:** Various fixes for 13.5 and Sonoma VM creation failure.

### 3.3.3 (3.3.3.168) - July 10th 2023

{{< hint info >}}
- Addons upgrading is not required but is recommended.
{{< /hint >}}

{{< hint warning >}}

ARM issues:

- Nested virtualization is not functional inside of VMs yet.
- `anka view` is partially broken and require double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- iCloud/Apple logins will fail inside of the VM. You can still log into your account through Apple's website and download apps through your developer account. Or, transfer them from the host into the VM with `anka cp`.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **Improvement:** 2023 M2 hardware support.
- **Bug Fix:** Disabling SIP in Sonoma was failing.
- **Bug Fix:** EC2 Users: `anka show` was hitting a deadlock on start.
- **Bug Fix:** Anka create fails if the VM can't access the internet or the host is using a proxy.


### 3.3.2 (3.3.2.166) - June 23th 2023

{{< hint info >}}
- Addons upgrading is not required but is recommended.
{{< /hint >}}

{{< hint warning >}}

ARM issues:

- Nested virtualization is not functional inside of VMs yet.
- `anka view` is partially broken and require double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- iCloud/Apple logins will fail inside of the VM. You can still log into your account through Apple's website and download apps through your developer account. Or, transfer them from the host into the VM with `anka cp`.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **Improvement:** `anka create` now uses [anka click scripts](https://github.com/veertuinc/anka-click-scripts/tree/main) for enabling auto-login.
- **Bug Fix:** `anka create` would randomly show `failed to enable VNC: Bad address`.
- **Bug Fix:** `anka show` was hitting a deadlock.
- **Bug Fix:** Some older addons were not able to be read.


### 3.3.1 (3.3.1.165) - June 13th 2023

{{< hint info >}}
- Addons upgrading is not required but is recommended.
{{< /hint >}}

{{< hint warning >}}

ARM issues:

- Nested virtualization is not functional inside of VMs yet.
- `anka view` is partially broken and require double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- iCloud/Apple logins will fail inside of the VM. You can still log into your account through Apple's website and download apps through your developer account. Or, transfer them from the host into the VM with `anka cp`.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **Improvement:** Support for macOS Sonoma.
- **Bug Fix:** Support for older Anka 2.x addons.

### 3.3.0 (3.3.0.164) - May 31st 2023

{{< hint info >}}
- Addons upgrading is not required but is recommended.
- (ARM ONLY) Delete and re-pull VM templates to host machines to take advantage of new performance and smaller disk usage changes.
{{< /hint >}}

{{< hint warning >}}

ARM issues:

- Nested virtualization is not functional inside of VMs yet.
- `anka view` is partially broken and require double clicking the VM name in the Anka.app VM listing. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- iCloud/Apple logins will fail inside of the VM. You can still log into your account through Apple's website and download apps through your developer account. Or, transfer them from the host into the VM with `anka cp`.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **New Feature:** Apply [VM Networking IP Filtering]({{< relref "whats-new/anka-3.3.0/index.md#vm-networking-ip-filtering" >}}) rules for VMs.
- **New Feature:** [Automated log in for autologin disabled VMs]({{< relref "whats-new/anka-3.3.0/index.md#automated-log-in-for-autologin-disabled-vms" >}}).
- **New Feature:** [(ARM ONLY) Support for FileVault in VMs]({{< relref "whats-new/anka-3.3.0/index.md#support-for-filevault-arm" >}}).
- **New Feature:** [(ARM ONLY) Trigger click scripts from within VMs, allowing UI specific interactions.]({{< relref "whats-new/anka-3.3.0/index.md#anka-click-scripts-inside-vm-arm" >}})
- **Improvement:** ARM and Intel PKGs have now been combined into a single installer.
- **Improvement:** `anka delete --cache` will also clean `vm_lib` directories.
- **Improvement:** To increase registry IO efficiency, we are now reusing TCP connections during registry operations.
- **Improvement:** Arm users will notice `anka config default_format` is now set to `1`. This indicates that the new 3.3.0 image format will be used, increasing VM performance and decreasing disk usage by VM templates significantly.
- **Bug Fix:** `anka start -v` was not opening the Viewer window.
- **Bug Fix:** Fix for `failed to enable VNC: Operation timed out` while running `anka create`.
- **Bug Fix:** Fixes for `failed to get status of task after start: Operation timed out`, `ankanet: failed to get response, error 2`, and `failed to start: No such file or directory`.
- **Bug Fix:** Registry show output shows a failed status.
- **Bug Fix:** Eliminated `failed to open config (config.yaml): No such file or directory` log spam.
- **Bug Fix:** Creating VM on EC2 M1 was throwing `setup failed: Connection refused`.
- **Bug Fix:** Nested Virtualization is now disabled when `hw.hvapic` is enabled.
- **Bug Fix:** `anka stop -f` and `anka start` would rarely become stuck.

### 3.2.1 (3.2.1.155) (Intel) - Feb 15th 2023

{{< hint info >}}
Addons upgrading is not required but is recommended.
{{< /hint >}}

- **Bug Fix:** Marketplace AMI licensing fixes.

### 3.2.2 (3.2.2.158) (ARM) - March 13th 2023

{{< hint info >}}
Addons upgrading is not required but is recommended.
{{< /hint >}}

{{< hint warning >}}

Known issues:

- Nested virtualization is not functional inside of VMs yet.
- `anka view` and `anka start -v` are partially broken and require double clicking the VM name in the Anka.app VM listing. Also, the Anka viewer requires you first start the VM with `anka start -v`. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- iCloud/Apple logins will fail inside of the VM. You can still log into your account through Apple's website and download apps through your developer account. Or, transfer them from the host into the VM with `anka cp`.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **Bug Fix:** License fixes/support for M1 and M2 hardware.

### 3.2.1 (3.2.1.157) (ARM) - Feb 15th 2023

{{< hint info >}}
Addons upgrading is not required but is recommended.
{{< /hint >}}

{{< hint warning >}}

Known issues:

- Nested virtualization is not functional inside of VMs yet.
- `anka view` and `anka start -v` are partially broken and require double clicking the VM name in the Anka.app VM listing. Also, the Anka viewer requires you first start the VM with `anka start -v`. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- iCloud/Apple logins will fail inside of the VM. You can still log into your account through Apple's website and download apps through your developer account. Or, transfer them from the host into the VM with `anka cp`.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **Bug Fix:** Marketplace AMI licensing fixes.

### 3.2.0 (3.2.0.154) (Intel) - Jan 9th 2023

{{< hint info >}}
Addons upgrading from Anka 2.x is not required but is recommended.
{{< /hint >}}

- VMs suspended on Anka 2.x will need to be re-suspended on 3.x.
- The Controller Agent version that comes with Anka will start at `1.30.1` (ARM will be `1.22.0`). **Older versions of the Controller do not support Anka 3. You will need to upgrade your controller to at least 1.30.1.**
- Previously, `anka create` would create a suspended VM. Starting in this version, VMs are stopped.
- GUI (Anka.app) VM creation will produce a VM without macOS set up.
- `anka --machine-readable registry list` has a key name change from `id` to `uuid`.
- The `modify set` commands are deprecated and will not show in the `anka modify --help` output. Please migrate to using the new modify commands instead.
- Only macOS 10.15 guest version and above are supported by Veertu. If you're using an older version, do not upgrade addons to 3.x and they will continue to function.

### 3.2.0 (3.2.0.153) (ARM) - Nov 16th 2022

{{< hint info >}}
Addons upgrading is not required but is recommended.
{{< /hint >}}

{{< hint warning >}}

Known issues:

- Nested virtualization is not functional inside of VMs yet.
- `anka view` and `anka start -v` are partially broken and require double clicking the VM name in the Anka.app VM listing. Also, the Anka viewer requires you first start the VM with `anka start -v`. Both of these issues make VNC, which is enabled by default, a better route for accessing your VM.
- iCloud/Apple logins will fail inside of the VM. You can still log into your account through Apple's website and download apps through your developer account. Or, transfer them from the host into the VM with `anka cp`.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **Improvement:** Network stability (jenkins agents would sometimes suddenly disconnect).
- **Improvement:** Stability for Anka Create macOS setup process (VNC timeout, etc).
- **Improvement:** [Anka Click](https://github.com/veertuinc/anka-click-scripts) script support: Enabling "Reduce transparency" post-`anka create` to avoid dynamical wallpapers and other background changes from breaking image clicking.
- **Improvement:** Partially downloaded files (dot files under `img_lib_dir`) from `anka registry pull` are cleaned up after they are older than 1 day.
- **Bug Fix:** Pull/Conversion is happened on every VM Start request.
- **Bug Fix:** Controller Agent coming with Anka package was being installed and forcefully upgrading the version users already have.
- **Bug Fix:** Anka run was hanging when the VM received a `sudo reboot` (supports packer's expect disconnect feature).
- **Bug Fix:** `ANKA_DEFAULT_USER` and `ANKA_DEFAULT_PASSWD` did not allow users to change the default user and pass in the VM when using `anka create`.

### 3.1.1 (3.1.1.152) (ARM) - Oct 25th 2022

{{< hint info >}}
Addons upgrading is not required but is recommended.
{{< /hint >}}

{{< hint warning >}}

Known issues:

- Nested virtualization is not functional inside of VMs yet.
- `anka view` and `anka start -v` are partially broken and require double clicking the VM name in the Anka.app VM listing. Also, the Anka viewer requires you first start the VM with `anka start -v`. Both of these issues make VNC, which is enabled by default, a better route for accesing your VM.
- iCloud/Apple logins will fail inside of the VM. You can still log into your account through Apple's website and download apps through your developer account. Or, transfer them from the host into the VM with `anka cp`.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **Bug Fix:** Pulling was converting each and delaying VM start requests.
- **Bug Fix:** Various anka create automation script fixes.

### 3.1.0 (3.1.0.151) (ARM) - Oct 17th 2022

{{< hint info >}}
Addons upgrading is not required but is recommended.
{{< /hint >}}

{{< hint warning >}}

Known issues:

- Nested virtualization is not functional inside of VMs yet.
- `anka view` and `anka start -v` are partially broken and require double clicking the VM name in the Anka.app VM listing. Also, the Anka viewer requires you first start the VM with `anka start -v`. Both of these issues make VNC, which is enabled by default, a better route for accesing your VM.
- iCloud/Apple logins will fail inside of the VM. You can still log into your account through Apple's website and download apps through your developer account. Or, transfer them from the host into the VM with `anka cp`.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **Improvement:** MacOS installation through the `anka create` command is now automated.
    - SIP is now disabled by default inside of the VM.
    - VNC is now enabled by default inside of the VM.
- **Improvement:** VMs can be started in Recovery Mode from the CLI with `ANKA_START_MODE=2 anka start 12.6`.
- **Improvement:** The `anka create` command will now produce `stopped` state VMs (suspending is not supported by Apple yet).
- **Improvement:** [Shortened `anka modify` and `port-forwarding` command.]({{< relref "whats-new/anka-3.1.0/index.md#shortened-anka-modify-and-port-forwarding-command" >}})
- **Improvement:** Better handling of VM kernel panics.
- **Improvement:** Improved network performance and security.
- **Improvement:** The `anka list` command will now show the last accessed date of the VM.
- **Improvement:** Pulling an intel VM Template from the Registry will now throw a failure.
- **Improvement:** Anka license commands will warn about EULA needing to be accepted.
- **New Feature:** [The `anka create --list` command will display macOS versions available to target with `anka create -a` (which downloads the appropriate .ipsw and uses it for creation).]({{< relref "whats-new/anka-3.1.0/index.md#targeting-of-specific-macos-versions-with-anka-create--a" >}})
- **New Feature:** [You can now resize the VM's disk.]({{< relref "whats-new/anka-3.1.0/index.md#ability-to-resize-the-vms-disk" >}})
- **New Feature:** [Support for the Anka Build Cloud's UAKs when interacting with the registry commands.]({{< relref "whats-new/anka-3.1.0/index.md#support-for-the-anka-build-clouds-uaks-when-interacting-with-the-registry-commands" >}})
- **New Feature:** `ANKA_LOG_LEVEL="debug"` is available as a replacement for `anka --debug`.
- **Bug Fix:** `anka push -r` was not working to specify registry url to push to.
- **Bug Fix:** Disabled beta program enrollment for macOS.


### 3.0.1 (3.0.1.144) (ARM) - May 12th 2022

{{< hint info >}}
Addons upgrading is not required for features in this release. However, it's always recommended.
{{< /hint >}}

{{< hint warning >}}

Known issues:

- Nested virtualization is not functional inside of VMs yet.
- `anka view` does not function post-vm-start unless you started the VM with -v.
- In Anka 2 we enabled a minimal VNC by default, however it is not available in Anka 3.
- iCloud/Apple logins will fail inside of the VM. You can still log into your account through Apple's website and download apps through your developer account. Or, transfer them from the host into the VM with `anka cp`.
- Changing the display resolution dynamically fails.
- Physical device capture outside of USB devices like keyboard and "pointing" is not possible.

{{< /hint >}}

- **Bug Fix:** Curling a forwarded port which does not have the inner VM service/port running will no longer crash the VM.
- **Bug Fix:** `anka --machine-readable show` now shows proper #G value under `ram` key's value, instead of bytes.
- **Bug Fix:** EULA acceptance from GUI was not sticking.
- **Bug Fix:** `anka --machine-readable describe` port forwarding rules had a key name of `name` instead of `rule_name` which was in Anka 2.
- **Bug Fix:** `anka --machine-readable describe` port forwarding rules had no `host_port` set which packer was looking for.
- **Bug Fix:** Screenshot features are now available in the CLI and GUI app.
- **Bug Fix:** Cloning two VMs after setting `anka modify` to `bridge` was showing a new `creation_date` and the same IP in use in anka show (but not in the VMs).
- **Bug Fix:** You can now use certs to authenticate with pull and push commands.
- **Bug Fix:** Anka GUI App no longer default to using 2vCPUs if more are available.
- **Bug Fix:** Deleting a tag will now delete the associated .ank files properly.
- **Improvement:** Trying to use .app installers will now throw a clear error that they are not supported.
- **Improvement:** Support for Mac Studio hardware.
- **Improvement:** Custom `vm_lib_dir` will not be automatically created so that it doesn't prevent network volumes from mounting to that location with the proper name on reboot of the host.
- **Improvement:** We now show the internal screen sharing connection string if there is a corresponding port forwarding rule.
- **Improvement:** Expired licenses or licenses that do not support the command you're running will now throw a clear error.
- **New Feature:** Bridge network isolation is now available.

### 3.0.0 (3.0.0.140) - Feb 1st 2022

- This is our first release! Features are detailed in the documentation throughout this site!
