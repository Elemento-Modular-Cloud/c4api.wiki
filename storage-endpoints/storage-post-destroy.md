# *POST* `/api/v1.0/destroy`
Delete a disk on the cloud provider.
A client can delete a disk that it has created or any public volume.

## Request

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |
### Body
```json
{
  "volumeID": "ffffffff-ffff-ffff-ffff-ffffffffffff"
}
```
### Body Attributes
#### `volumeID`
**Type**: `string`
<br>
**Description**:<br>
The uuid4 that identifies the volume.

## Response

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
{
  "vid": "ffffffff-ffff-ffff-ffff-ffffffffffff"
}
```
### Body Attributes
#### `vid`
**Type**: `string`
<br>
**Description**:<br>
The uuid4 that identifies the deleted volume.