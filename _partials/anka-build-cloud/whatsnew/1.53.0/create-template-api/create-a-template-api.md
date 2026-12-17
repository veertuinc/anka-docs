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
