# *DELETE* `/api/v1.0/kaas/delete`
Delete an kaas bucket by its id whether empty or not.

## Request

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
{
  "id": "ffffffff-ffff-ffff-ffff-ffffffffffff"
}
```
### Body Attributes
#### `id`
**Type**: `string`
<br>
**Description**:<br>
The unique identifier of the Kubernetes cluster.

## Response

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
{
  "status": "kaas <service_id> deleted successfully"
}
```
### Body Attributes
#### `status`
**Type**: `string`
<br>
**Description**:<br>
A message indicating the success of the operation.