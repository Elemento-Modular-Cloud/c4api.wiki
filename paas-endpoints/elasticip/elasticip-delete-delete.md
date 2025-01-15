# *DELETE* `/api/v1.0/elasticip/delete`
Delete an elastic ip by its id.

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
The unique identifier of the elastic ip.

## Response

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
{
  "status": "elasticip <service_id> deleted successfully"
}
```
### Body Attributes
#### `status`
**Type**: `string`
<br>
**Description**:<br>
A message indicating the success of the operation.