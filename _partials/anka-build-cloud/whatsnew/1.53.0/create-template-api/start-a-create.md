**Description:** Queue `anka create` on one node. The node applies the hardware, account, network, port, and IP filter settings, pushes the template with `tag`, and deletes the local VM.  
**Path:** /api/v1/vm/create  
**Method:** POST  
**Required Data Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| name | string | Template name. Required. It cannot start with `-`, and it cannot contain spaces, `/`, `\`, `..`, or control characters. |
| tag | string | Registry tag. Required. It cannot start with `-` or contain spaces or control characters. |
| macos_version | string | `latest`, or a numeric version with up to three parts, such as `27` or `27.2.1`. Send this or `installer_url`, not both. |
| installer_url | string | `http` or `https` URL whose path ends in `.ipsw`. The URL cannot include credentials. The host cannot be localhost, a loopback address, a link-local address, an unspecified address, a multicast address, or a cloud metadata host. |
| node_id | string | Online node id. A node in Drain Mode is online. Send this, `group_id`, or both. |
| group_id | string | Node group id. With only `group_id`, the Controller picks the active node in the group with the most free disk. A node already in Drain Mode is not picked. With both ids, `node_id` must belong to the group. Node groups are rejected when resource management is on. |

**Optional Data Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| description | string | Tag description. |
| delete_existing | bool | When true, delete a stopped, non-managed local VM with this exact name before create starts, and delete the VM if create fails. When false or omitted, a failed create leaves the VM on the node, and create fails if that name already exists. A running VM or a managed VM is not deleted. |
| owner_group | string | Permission group name. Required when resource management is on. The caller must belong to the group. |
| vcpu | int | vCPU count. When set, the value must be 3 or more. Omit it to use Anka's default. |
| vram | int | RAM in MB. When set, the value must be 1 or more. Omit it to use Anka's default. |
| disk | object | `{"size":"128G"}`. `size` is a whole number with an optional uppercase `T`, `G`, `M`, or `K` suffix. A leading zero is rejected. `128GB` is rejected. |
| guest_user | string | Guest account name. Empty keeps `anka`. The value cannot contain newlines or `=`. |
| guest_password | string | Guest account password. Empty keeps `admin`. The value cannot contain newlines. It is not returned by the status calls. |
| network_mode | string | `shared`, `host`, `bridge`, or `disconnected`. |
| bridge | string | Bridge interface. Only when `network_mode` is `bridge`. It cannot start with `-` or contain spaces. If `network_mode` is omitted and `bridge` or `vlan_tag` is set, the mode becomes `bridge`. |
| vlan_tag | string | VLAN id from `0` to `4094`, sent as a string. Only when `network_mode` is `bridge`. |
| network_local | string | `forceon` allows VM-host connections (`anka modify --local`). `forceoff` prevents them (`--no-local`). |
| port_forwarding | list | Port rules. See the object below. The API does not fill blank rule fields. |
| network_filter | string | IP filter rules, one per line. Each line must start with `block` or `pass`. The first match decides the packet. The rules are stored in the template. At most 16384 bytes. Omit the field to leave filtering off. |
| drain_node | bool | Put the node in Drain Mode and wait until running VMs finish. The node does not start other VMs until this create finishes. The previous drain setting returns after the last drain create on that node finishes. |
| resource_mode | bool | Wait until free vCPU and RAM can fit this create, then switch the node to resource mode and hold that vCPU and RAM. A VM that does not fit cannot start while the create runs. If `vcpu` or `vram` is omitted, the node reserves its Anka defaults. The previous capacity mode returns after the last resource-mode create on that node finishes. |

Send `drain_node` or `resource_mode`, or omit both. Both `true` is rejected. Omit both to start the create without changing the node's drain setting or capacity mode. The Create page always sends one of them and starts on drain mode.

The node runs one create at a time. Another request for that node stays `pending` until the node takes it.

**port_forwarding object:**

| Parameter | Type | Description |
| --- | --- | --- |
| name | string | Required. It cannot start with `-` or contain spaces or control characters. A repeated name is rejected. |
| guest_port | string | Required. A decimal port from 0 through 65535. |
| host_port | string | Optional. A decimal port from 0 through 65535. Omit it and Anka assigns a host port from 10000. |
| host_ip | string | Optional host IP. |

A repeated guest port and host port pair is rejected. When `host_ip` is set, it is part of that pair.

**Returns:**

- *status:* `OK` or `FAIL`
- *body:* `{"request_id":"<id>"}` on success
- *message:* Error text when status is `FAIL`
