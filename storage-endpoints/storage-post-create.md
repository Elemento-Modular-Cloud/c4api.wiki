# *POST* `/api/v1.0/create`
Create a disk on the cloud provider.

## Request

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
{
  "creatorID": "ffffffff-ffff-ffff-ffff-ffffffffffff",
  "name": "cool_volume",
  "private": false,
  "readonly": false,
  "shareable": false,
  "bootable": true,
  "size": 10
}
```
### Body Attributes
#### `creatorID`
**Type**: `string`
<br>
**Description**:<br>
The uuid4 that identifies the client.
<br>
#### `name`
**Type**: `string`
<br>
**Description**:<br>
The name of the volume given by the client.
<br>
#### `private`
**Type**: `boolean`
<br>
**Description**:<br>
Whether the volume is private or public.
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
#### `bootable`
**Type**: `boolean`
<br>
**Description**:<br>
Whether the volume is bootable.
<br>
#### `size`
**Type**: `integer`
<br>
**Description**:<br>
The size of the volume in GB.

## Response
Brief description.

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

**NOTE**: The `async` header is optional. If set to `true`,
the request will be processed asynchronously and the response will contain a `poolingURL`
with the URL to check the status of the request.
If set to `false`, the request will be processed synchronously and the response will contain the result of the request.

### Body

### Synchronous Response
```json
{
  "creatorID": "ffffffff-ffff-ffff-ffff-ffffffffffff",
  "name": "volume",
  "private": false,
  "bootable": true,
  "readonly": false,
  "shareable": false,
  "size": 100,
  "vid": "ffffffff-ffff-ffff-ffff-ffffffffffff"
}
```
### Body Attributes
The response is the same as the [request](#body-attributes) with the addition of the following attribute:
#### `vid`
**Type**: `string`
<br>
**Description**:<br>
The uuid4 that identifies the volume.

### Async Response 
```json
{
  "vid": "ffffffff-ffff-ffff-ffff-ffffffffffff",
  "poolingURL": "https://<meson_ip>:7772/api/v1.0/running/<vid>"
}
```
### Body Attributes
#### `vm_uid`
**Type**: `string`
<br>
**Description**:<br>
The unique identifier of the volume on the cloud provider.
<br>

#### `poolingURL`
**Type**: `string`
<br>
**Description**:<br>
The URL to check the status of the request.