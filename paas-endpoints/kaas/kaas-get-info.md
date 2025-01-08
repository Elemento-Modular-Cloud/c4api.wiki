# *GET* `/api/v1.0/kaas/info`
Retrieve a kubernetes cluster bucket by its id.

## Request

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body`
```json
{
  "service_id": "ffffffff-ffff-ffff-ffff-ffffffffffff"
}
```
### Body Attributes
#### `service_id`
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
The same JSON object as in the [[create response|kaas-post-create]] endpoint.