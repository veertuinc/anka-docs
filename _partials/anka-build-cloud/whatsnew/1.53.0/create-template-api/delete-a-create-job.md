**Description:** Remove a finished job and, when present, its debug log and screenshots. A job that is still `pending`, `creating`, `configuring`, or `pushing` returns 409 with message `create request is still running`. Stop it first. If those files exist and the Registry cannot delete them, the job stays and the call returns 500. A missing diagnostic directory still removes the job.  
**Path:** /api/v1/vm/create  
**Method:** DELETE  
**Required Query Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| id | string | `request_id` to remove. |
