# *POST* `/api/v1.0/info`
Returns information about a disk by volume uid.

## Request

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
{
 "volume_id": "ffffffff-ffff-ffff-ffff-ffffffffffff"
}
```
### Body Attributes
#### `volume_id`
**Type**: `string`
<br>
**Description**:<br>
The uuid4 that identifies the volume.

## Response
A JSON object representing the disk.

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
**NOTE**: The same JSON object of [[accessible|storage-post-accessible]].