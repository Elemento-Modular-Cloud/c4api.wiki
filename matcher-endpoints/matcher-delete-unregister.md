# *DELETE* `/api/v1.0/unregister`
Deletes the virtual machine from the cloud provider by a given id.
It stops the billing.

## Request

### Headers
| Header         | Value            |
|----------------|------------------|
| content-type   | application/json |

### Body
```json
{
  "client_uid": "ffffffff-ffff-ffff-ffff-ffffffffffff",
  "vm_id": "ffffffff-ffff-ffff-ffff-ffffffffffff"
}
```
### Body Attributes
#### `client_uid`
**Type**: `string`
<br>
**Description**:<br>
The unique identifier of the client, used for security reasons.
<br>
#### `vm_id`
**Type**: `string`
<br>
**Description**:<br>
The unique identifier of the virtual machine to be deleted.


## Response

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
{
  "unregistered": true,
  "uniqueID": "ffffffff-ffff-ffff-ffff-ffffffffffff"
}
```
### Body Attributes
#### `unregistered`
**Type**: `boolean`
<br>
**Description**:<br>
If the virtual machine was successfully deleted.
<br>
#### `uniqueID`
**Type**: `string`
<br>
**Description**:<br>
The unique identifier of the virtual machine that was deleted.
