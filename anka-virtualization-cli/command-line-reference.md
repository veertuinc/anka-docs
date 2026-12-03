---
date: 2019-12-12T00:00:00-00:00
title: "Command-line Reference"
weight: 2
description: >
  Anka CLI Reference 
---

## Environment Variables

By default, all `anka config` options are available as Environment Variables by simply converting their name to uppercase and prefixing it with `ANKA_`. So, `default_user` becomes `ANKA_DEFAULT_USER` **and the ENV takes precedence**.

Outside of the config environment variables, there are a few others you might find useful:

| Name | Description |
| --- | --- |
| ANKA_REGISTRY                   | The URL of the registry to use for anka pull/push/registry commands |
| ANKA_NETWORK_MODE               | Allow setting network mode when running `anka create` |
| ANKA_NETWORK_CONTROLLER         | Allow setting network controller when running `anka create` |
| ANKA_DISK_CONTROLLER            | Allow setting disk controller when running `anka create` |
| ANKA_MACHINE_READABLE           | Whether or not commands return machine readable |
| ANKA_DEBUG                      | Set to `1` and this will allow click scripts to output /tmp/_last* png files for debugging. |
| ANKA_START_MODE                 | Allow starting the VM in normal or recovery mode. Recovery mode is `2`. |
| ANKA_REGISTRY_API_KEY_ID        | The UAK ID to use for registry commands. |
| ANKA_REGISTRY_API_KEY           | The UAK private key file location for registry commands |
| ANKA_HOSTNAME                   | Allows to specify VM host name on VM start |
| ANKA_BRIDGE                     | The name of the network bridge name to target. |
| ANKA_CREATE_VNC                 | Set to `0` to disable executing the VNC enable step/script in `anka create`. |
| ANKA_CREATE_SIP                 | Set to `0` to disable executing the SIP disabling step/script in `anka create`. |
| ANKA_DEFAULT_USER_NAME          | The name to use when creating the macOS user in the VM. By default, this is `Anka`. Do not confuse this with `ANKA_DEFAULT_USER` which is `anka`. |

---

{{< include file="_partials/sudo-non-sudo-anka-cli.md" >}}

{{< include file="_partials/anka-virtualization-cli/command-line-reference/_index.md" >}}
## List
{{< include file="_partials/anka-virtualization-cli/command-line-reference/list/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/list/_example.md" >}}
## Config
{{< include file="_partials/anka-virtualization-cli/command-line-reference/config/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/config/_example.md" >}}
## Show
{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/_extra.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/_example.md" >}}
### show {name/uuid} name
{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/name/_index.md" >}}
### show {name/uuid} uuid
{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/uuid/_index.md" >}}
### show {name/uuid} description
{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/description/_index.md" >}}
### show {name/uuid} tag
{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/tag/_index.md" >}}
### show {name/uuid} cpu
{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/cpu/_index.md" >}}
### show {name/uuid} ram
{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/ram/_index.md" >}}
### show {name/uuid} display
{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/display/_index.md" >}}
### show {name/uuid} disk
{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/disk/_index.md" >}}
### show {name/uuid} network
{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/network/_index.md" >}}
### show {name/uuid} port
{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/port/_index.md" >}}
### show {name/uuid} label
{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/label/_index.md" >}}
### show {name/uuid} mount
{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/mount/_index.md" >}}
## Modify
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/_index.md" >}}
### modify {name/uuid} add
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/add/_index.md" >}}
#### modify {name/uuid} add network
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/add/network/_index.md" >}}
#### modify {name/uuid} add port
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/add/port/_index.md" >}}
#### modify {name/uuid} add label
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/add/label/_index.md" >}}
### modify {name/uuid} delete
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/delete/_index.md" >}}
#### modify {name/uuid} delete network
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/delete/network/_index.md" >}}
#### modify {name/uuid} delete disk
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/delete/disk/_index.md" >}}
#### modify {name/uuid} delete port
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/delete/port/_index.md" >}}
#### modify {name/uuid} delete label
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/delete/label/_index.md" >}}
#### modify {name/uuid} delete mount
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/delete/mount/_index.md" >}}
### modify {name/uuid} name
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/name/_index.md" >}}
### modify {name/uuid} cpu
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/cpu/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/cpu/_example.md" >}}
### modify {name/uuid} ram
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/ram/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/ram/_example.md" >}}
### modify {name/uuid} network
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/network/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/network/_extra.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/network/_example.md" >}}
### modify {name/uuid} port
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/port/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/port/_example.md" >}}
### modify {name/uuid} disk
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/disk/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/disk/_extra.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/disk/_example.md" >}}
### modify {name/uuid} display
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/display/_index.md" >}}
### modify {name/uuid} label
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/label/_index.md" >}}
### modify {name/uuid} mount
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/mount/_index.md" >}}
## View
{{< include file="_partials/anka-virtualization-cli/command-line-reference/view/_index.md" >}}
## Run
{{< include file="_partials/anka-virtualization-cli/command-line-reference/run/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/run/_extra.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/run/_example.md" >}}
## Create
{{< include file="_partials/anka-virtualization-cli/command-line-reference/create/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/create/_extra.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/create/_example.md" >}}

To create a VM from a file that lists [OCI tags]({{< relref "templates-and-registries/using-an-oci-registry/oci-tags.md" >}}), see [Creating VMs with an Ankafile]({{< relref "anka-virtualization-cli/getting-started/creating-vms/creating-vms-with-an-ankafile.md" >}}).
## Start
{{< include file="_partials/anka-virtualization-cli/command-line-reference/start/_index.md" >}}
## Stop
{{< include file="_partials/anka-virtualization-cli/command-line-reference/stop/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/stop/_extra.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/stop/_example.md" >}}
## Clone
{{< include file="_partials/anka-virtualization-cli/command-line-reference/clone/_index.md" >}}
## Push
{{< include file="_partials/anka-virtualization-cli/command-line-reference/push/_index.md" >}}

`--thin` and `push_mode` apply only to an OCI registry. Prefer `--thin` to push a tool as a thin tag. See [Thin pushes and pulls]({{< relref "templates-and-registries/templates-and-tags.md#thin-pushes-and-pulls" >}}) and [Push OCI tags]({{< relref "templates-and-registries/using-an-oci-registry/oci-tags.md#push-oci-tags" >}}).
## Pull
{{< include file="_partials/anka-virtualization-cli/command-line-reference/pull/_index.md" >}}

`--thin`, `--transform`, and `--dry-run` apply when you pull a thin tag. See [Pull OCI tags]({{< relref "templates-and-registries/using-an-oci-registry/oci-tags.md#pull-oci-tags" >}}).

A later `anka pull --thin` of the same layer digest prints `already up-to-date` and leaves the VM unchanged. The local thin tag stays until you delete it, or until you pull a full tag with `--shrink`. See [A thin tag is applied once]({{< relref "templates-and-registries/using-an-oci-registry/oci-tags.md#a-thin-tag-is-applied-once" >}}).
## Mount
{{< include file="_partials/anka-virtualization-cli/command-line-reference/mount/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/mount/_extra.md" >}}
## Unmount
{{< include file="_partials/anka-virtualization-cli/command-line-reference/unmount/_index.md" >}}
## Usb
{{< include file="_partials/anka-virtualization-cli/command-line-reference/usb/_index.md" >}}
### usb list
{{< include file="_partials/anka-virtualization-cli/command-line-reference/usb/list/_index.md" >}}
### usb claim
{{< include file="_partials/anka-virtualization-cli/command-line-reference/usb/claim/_index.md" >}}
### usb release
{{< include file="_partials/anka-virtualization-cli/command-line-reference/usb/release/_index.md" >}}
## Attach
{{< include file="_partials/anka-virtualization-cli/command-line-reference/attach/_index.md" >}}
## Detach
{{< include file="_partials/anka-virtualization-cli/command-line-reference/detach/_index.md" >}}
## Reboot
{{< include file="_partials/anka-virtualization-cli/command-line-reference/reboot/_index.md" >}}
## Delete
{{< include file="_partials/anka-virtualization-cli/command-line-reference/delete/_index.md" >}}
## Registry
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/_index.md" >}}
### registry add
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/add/_index.md" >}}
### registry set
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/set/_index.md" >}}
### registry remove
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/remove/_index.md" >}}
### registry list
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/list/_index.md" >}}
### registry show
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/show/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/show/_extra.md" >}}
#### registry show {name/uuid} name
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/show/name/_index.md" >}}
#### registry show {name/uuid} uuid
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/show/uuid/_index.md" >}}
#### registry show {name/uuid} description
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/show/description/_index.md" >}}
#### registry show {name/uuid} tag
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/show/tag/_index.md" >}}
#### registry show {name/uuid} cpu
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/show/cpu/_index.md" >}}
#### registry show {name/uuid} ram
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/show/ram/_index.md" >}}
#### registry show {name/uuid} display
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/show/display/_index.md" >}}
#### registry show {name/uuid} disk
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/show/disk/_index.md" >}}
#### registry show {name/uuid} network
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/show/network/_index.md" >}}
#### registry show {name/uuid} port
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/show/port/_index.md" >}}
#### registry show {name/uuid} label
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/show/label/_index.md" >}}
### registry push
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/push/_index.md" >}}
### registry pull
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/pull/_index.md" >}}
### registry revert
{{< include file="_partials/anka-virtualization-cli/command-line-reference/registry/revert/_index.md" >}}
## Cp
{{< include file="_partials/anka-virtualization-cli/command-line-reference/cp/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/cp/_extra.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/cp/_example.md" >}}
## License
{{< include file="_partials/anka-virtualization-cli/command-line-reference/license/_index.md" >}}
### license show
{{< include file="_partials/anka-virtualization-cli/command-line-reference/license/show/_index.md" >}}
### license activate
{{< include file="_partials/anka-virtualization-cli/command-line-reference/license/activate/_index.md" >}}
### license validate
{{< include file="_partials/anka-virtualization-cli/command-line-reference/license/validate/_index.md" >}}
### license remove
{{< include file="_partials/anka-virtualization-cli/command-line-reference/license/remove/_index.md" >}}
### license accept-eula
{{< include file="_partials/anka-virtualization-cli/command-line-reference/license/accept-eula/_index.md" >}}
## Export
{{< include file="_partials/anka-virtualization-cli/command-line-reference/export/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/export/_extra.md" >}}
## Import
{{< include file="_partials/anka-virtualization-cli/command-line-reference/import/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/import/_extra.md" >}}

To move an OCI tag with `anka export` and `anka import`, see [Export and import an OCI tag]({{< relref "anka-virtualization-cli/getting-started/creating-vms/exporting-and-importing-vms.md#export-and-import-an-oci-tag" >}}).
## Log
{{< include file="_partials/anka-virtualization-cli/command-line-reference/log/_index.md" >}}
### log clean
{{< include file="_partials/anka-virtualization-cli/command-line-reference/log/clean/_index.md" >}}