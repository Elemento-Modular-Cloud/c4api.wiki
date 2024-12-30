# *POST* `/api/v1.0/accessible`
Returns all visible disks for a client.
Returns all private volumes created by the client and all public volumes.

## Request

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body

```json
{
  "client_uid": "ffffffff-ffff-ffff-ffff-ffffffffffff"
}
```
### Body Attributes
#### `client_uid`
**Type**: `string`
<br>
**Description**:<br>
The uuid4 that identifies the client.
<br>
## Response
A list of JSON objects, each representing a disk.

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
[
  {
    "vid": "ffffffff-ffff-ffff-ffff-ffffffffffff",
    "name": "cool_volume",
    "creatorID": "ffffffff-ffff-ffff-ffff-ffffffffffff",
    "private": false,
    "bootable": true,
    "readonly": false,
    "shareable": false,
    "size": 256000
  }
]
```
### Body Attributes
#### `vid`
**Type**: `string`
<br>
**Description**:<br>
The uuid4 that identifies the volume.
<br>
#### `name`
**Type**: `string`
<br>
**Description**:<br>
The name of the volume given by the client.
<br>
#### `creatorID`
**Type**: `string`
<br>
**Description**:<br>
The uuid4 that identifies the client that created the volume.
<br>
#### `private`
**Type**: `boolean`
<br>
**Description**:<br>
Whether the volume is private or public.
<br>
#### `bootable`
**Type**: `boolean`
<br>
**Description**:<br>
Whether the volume is bootable.
<br>
#### `readonly`
**Type**: `boolean`
<br>
**Description**:<br>
Whether the volume is read-only.
<br>
#### `shareable`
**Type**: `boolean`
<br>
**Description**:<br>
Whether the volume is shareable between more machines.
<br>
#### `size`
**Type**: `integer`
<br>
**Description**:<br>
The size of the volume in GB.