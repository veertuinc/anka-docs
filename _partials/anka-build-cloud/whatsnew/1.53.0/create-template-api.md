### Create a template API {#create-template-api}

Starting in 1.53.0, this API runs `anka create` on one node, pushes the VM to the Registry, and then deletes the local VM. You start a job and poll it. The Controller keeps the job for 24 hours. The guest password is sent to the node and is not stored in the job.

The Controller UI for this API is [Templates > Create]({{< relref "anka-build-cloud/getting-started/registry-vm-templates-and-tags.md#create-template" >}}). The page fills some defaults before it calls this API. The API does not. `name` and `tag` are required here. An empty tag does not become `vanilla`.

When authorization is on, every call on this page requires **Create** under **Create Template** (`create_vm_template`). When resource management is on:

- `POST /api/v1/vm/create` requires `owner_group`. The caller must belong to that group, and that group needs **Create Instance** on the chosen node.
- `GET /api/v1/vm/create/versions` requires **Create Instance** on `node_id`.
- Status, cancel, delete, and diagnostic calls for a job with an `owner_group` require membership in that group. A list call omits jobs for other groups.
- After a successful push, that group can list the template, pull it, push a tag, delete or revert it, and read its config.

Diagnostic downloads use the Controller's Registry credentials. The caller does not need the Registry `download_file` permission.

A failed call returns JSON:

```json
{"status":"FAIL","message":"name is required and cannot contain spaces, path separators, or control characters"}
```

| HTTP status | When |
| --- | --- |
| 400 | The request is invalid. |
| 403 | Authorization or resource management rejected the caller. |
| 404 | The node, group, job, or diagnostic file does not exist. |
| 409 | The node is not online, the job is already finished, or the job is still running. |
| 500 | The Controller could not complete the call. `message` is `Internal server error`. |

#### Start a create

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

##### Example

```shell
curl -sS -X POST "http://anka.controller:8090/api/v1/vm/create" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "27.2.1-26B131",
    "macos_version": "latest",
    "tag": "vanilla",
    "node_id": "f8707005-4630-4c9c-8403-c9c5964097f6",
    "vcpu": 4,
    "vram": 8192,
    "disk": {"size": "128G"},
    "network_mode": "shared",
    "network_local": "forceon",
    "drain_node": true
  }'
```

```json
{"status":"OK","message":"","body":{"request_id":"2230cf19-698d-4ba6-99aa-6dd13bf37889"}}
```

An IPSW create sends `installer_url` instead of `macos_version`:

```shell
curl -sS -X POST "http://anka.controller:8090/api/v1/vm/create" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "macos-from-ipsw",
    "installer_url": "https://example.com/UniversalMac.ipsw",
    "tag": "vanilla",
    "group_id": "2f0e1c0a-1111-2222-3333-444455556666"
  }'
```

#### Get a create job

**Description:** Return one create job.  
**Path:** /api/v1/vm/create  
**Method:** GET  
**Required Query Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| id | string | `request_id` returned by start. |

`status` moves through `pending`, `creating`, `configuring`, and `pushing`, then `done` or `error`.

`progress` is a fraction from `0` to `1`. `progress_known` is true after Anka has sent a progress value, including `0`, and when the job is `done`. Show a percent only when `progress_known` is true. `0.01` is 1%. A status change with no new value clears the previous percent, so `configuring` does not keep the create percent.

`options` is the request body without `guest_password`. `disk` is returned as `disk_size`, a string such as `128G`.

On success, `status` is `done`, `progress` is `1`, `progress_known` is true, and `template_id` is the Registry template id. `access_granted` is true when an owner group was set and the template grant succeeded. `access_error` is set when the push succeeded and the grant did not. Without `owner_group`, `access_granted` stays false.

On failure, `status` is `error` and `error` is the message. A stopped job uses `Stopped`. If create itself failed, `diagnostics.screenshots` may list `_last*.png` names and `diagnostics.log` may be true. `diagnostics_error` means those files could not be stored.

If the push succeeds and the node cannot delete the local VM, `status` is `done` and `error` is the delete message.

**Returns:**

- *status:* `OK` or `FAIL`
- *body:* Create job object
- *message:* Error text when status is `FAIL`. A missing id returns 400. An unknown id returns 404. An id with spaces, `/`, `\`, or `..` returns 400.

##### Example

```shell
curl -sS "http://anka.controller:8090/api/v1/vm/create?id=2230cf19-698d-4ba6-99aa-6dd13bf37889"
```

```json
{
  "status": "OK",
  "message": "",
  "body": {
    "id": "2230cf19-698d-4ba6-99aa-6dd13bf37889",
    "status": "creating",
    "progress": 0.03,
    "progress_known": true,
    "node_id": "f8707005-4630-4c9c-8403-c9c5964097f6",
    "name": "27.2.1-26B131",
    "tag": "vanilla",
    "created": 1763379298,
    "access_granted": false,
    "options": {
      "name": "27.2.1-26B131",
      "macos_version": "latest",
      "vcpu": 4,
      "vram": 8192,
      "disk_size": "128G",
      "node_id": "f8707005-4630-4c9c-8403-c9c5964097f6",
      "network_mode": "shared",
      "network_local": "forceon",
      "tag": "vanilla",
      "drain_node": true
    }
  }
}
```

A finished job:

```json
{
  "status": "OK",
  "message": "",
  "body": {
    "id": "2230cf19-698d-4ba6-99aa-6dd13bf37889",
    "status": "done",
    "progress": 1,
    "progress_known": true,
    "node_id": "f8707005-4630-4c9c-8403-c9c5964097f6",
    "name": "27.2.1-26B131",
    "tag": "vanilla",
    "template_id": "d937553f-ab5f-405a-8d91-198f5001794e",
    "created": 1763379298,
    "access_granted": false
  }
}
```

#### List create jobs

**Description:** Return the stored create jobs.  
**Path:** /api/v1/vm/create  
**Method:** GET  
**Query Parameters:** none  

The body is an array of the same job objects as Get a create job. With resource management on, jobs for other owner groups are omitted.

##### Example

```shell
curl -sS "http://anka.controller:8090/api/v1/vm/create"
```

#### Cancel a create

**Description:** Stop a job whose status is `pending`, `creating`, `configuring`, or `pushing`. A finished job returns 409 with message `create request is already finished`. Poll Get a create job until `error` is `Stopped`. If the VM was never created, the node does not delete a VM.  
**Path:** /api/v1/vm/create/cancel  
**Method:** POST  
**Required Query Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| id | string | `request_id` to stop. |

##### Example

```shell
curl -sS -X POST "http://anka.controller:8090/api/v1/vm/create/cancel?id=2230cf19-698d-4ba6-99aa-6dd13bf37889"
```

```json
{"status":"OK","message":""}
```

#### Delete a create job

**Description:** Remove a finished job and, when present, its debug log and screenshots. A job that is still `pending`, `creating`, `configuring`, or `pushing` returns 409 with message `create request is still running`. Stop it first. If those files exist and the Registry cannot delete them, the job stays and the call returns 500. A missing diagnostic directory still removes the job.  
**Path:** /api/v1/vm/create  
**Method:** DELETE  
**Required Query Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| id | string | `request_id` to remove. |

##### Example

```shell
curl -sS -X DELETE "http://anka.controller:8090/api/v1/vm/create?id=2230cf19-698d-4ba6-99aa-6dd13bf37889"
```

```json
{"status":"OK","message":""}
```

#### List macOS versions

**Description:** Return the macOS versions cached on a node. The node refreshes this list from `anka create --list` about every 30 minutes.  
**Path:** /api/v1/vm/create/versions  
**Method:** GET  
**Required Query Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| node_id | string | Node id. An unknown node returns 404. |

**Version object:**

| Property | Type | Description |
| --- | --- | --- |
| version | string | macOS version. |
| build | string | macOS build. |
| post_date | string | Post date, `YYYY-MM-DD`. |
| latest | bool | True for the newest version on that node. |

##### Example

```shell
curl -sS "http://anka.controller:8090/api/v1/vm/create/versions?node_id=f8707005-4630-4c9c-8403-c9c5964097f6"
```

```json
{
  "status": "OK",
  "message": "",
  "body": [
    {"version": "27.2.1", "build": "26B131", "post_date": "2026-11-01", "latest": true}
  ]
}
```

#### Download the debug log

**Description:** Return the create debug log as `text/plain`. This file exists only when the job's `diagnostics.log` is true. Otherwise the call returns 404 with message `create debug log is not available`.  
**Path:** /api/v1/vm/create/diagnostics/log  
**Method:** GET  
**Required Query Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| id | string | `request_id`. |

The response body is the log text. It is not the JSON status envelope.

##### Example

```shell
curl -sS "http://anka.controller:8090/api/v1/vm/create/diagnostics/log?id=2230cf19-698d-4ba6-99aa-6dd13bf37889"
```

#### Download a screenshot

**Description:** Return one failure screenshot as `image/png`. `name` must be one of `diagnostics.screenshots`. It must be a `_last*.png` file name, with no path. Any other name returns 400 with message `invalid screenshot name`.  
**Path:** /api/v1/vm/create/diagnostics/screenshot  
**Method:** GET  
**Required Query Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| id | string | `request_id`. |
| name | string | Screenshot file name from `diagnostics.screenshots`, such as `_last.png`. |

##### Example

```shell
curl -sS -o _last.png "http://anka.controller:8090/api/v1/vm/create/diagnostics/screenshot?id=2230cf19-698d-4ba6-99aa-6dd13bf37889&name=_last.png"
```
