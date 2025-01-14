# *DELETE* `/api/v1.0/loadbalancer/delete`
Delete an load balancer by its id.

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
The unique identifier of the load balancer.

## Response

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
{
  "status": "loadbalancer <service_id> deleted successfully"
}
```
### Body Attributes
#### `status`
**Type**: `string`
<br>
**Description**:<br>
A message indicating the success of the operation.