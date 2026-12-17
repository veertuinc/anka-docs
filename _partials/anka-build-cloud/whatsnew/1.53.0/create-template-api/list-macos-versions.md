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
