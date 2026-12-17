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
