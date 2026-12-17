**Description:** Return one failure screenshot as `image/png`. `name` must be one of `diagnostics.screenshots`. It must be a `_last*.png` file name, with no path. Any other name returns 400 with message `invalid screenshot name`.  
**Path:** /api/v1/vm/create/diagnostics/screenshot  
**Method:** GET  
**Required Query Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| id | string | `request_id`. |
| name | string | Screenshot file name from `diagnostics.screenshots`, such as `_last.png`. |
