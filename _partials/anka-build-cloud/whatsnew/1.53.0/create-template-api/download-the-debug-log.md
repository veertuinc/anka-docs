**Description:** Return the create debug log as `text/plain`. This file exists only when the job's `diagnostics.log` is true. Otherwise the call returns 404 with message `create debug log is not available`.  
**Path:** /api/v1/vm/create/diagnostics/log  
**Method:** GET  
**Required Query Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| id | string | `request_id`. |

The response body is the log text. It is not the JSON status envelope.
