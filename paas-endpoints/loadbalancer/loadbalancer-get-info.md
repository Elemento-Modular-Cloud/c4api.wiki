# *GET* `/api/v1.0/loadbalancer/info`
Retrieve an load balancer bucket by its id.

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
The unique identifier of the load balancer.

## Response

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
The same JSON object as in the [[running|loadbalancer-get-running]] endpoint.