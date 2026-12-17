**Description:** Stop a job whose status is `pending`, `creating`, `configuring`, or `pushing`. A finished job returns 409 with message `create request is already finished`. Poll Get a create job until `error` is `Stopped`. If the VM was never created, the node does not delete a VM.  
**Path:** /api/v1/vm/create/cancel  
**Method:** POST  
**Required Query Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| id | string | `request_id` to stop. |
