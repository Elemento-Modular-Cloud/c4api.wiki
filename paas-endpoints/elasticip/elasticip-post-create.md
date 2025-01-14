# *POST* `/api/v1.0/elasticip/create`
Creates a new elastic ip on the cloud provider.

## Request

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |
| Async        | boolean          |

**NOTE**: The `async` header is optional. If set to `true`,
the request will be processed asynchronously and the response will contain a `poolingURL`
with the URL to check the status of the request.
If set to `false`, the request will be processed synchronously and the response will contain the result of the request.

### Body
```json
{
  "name": "cool-ip",
  "client_uid": "ffffffff-ffff-ffff-ffff-ffffffffffff"
}
```
### Body Attributes
#### `name`
**Type**: `string`
<br>
**Description**:<br>
The name of the elastic ip.
<br>
#### `client_uid`
**Type**: `string`
<br>
**Description**:<br>
The unique identifier of the client.

## Response

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body

### Synchronous Response
```json
{
  "id": "ffffffff-ffff-ffff-ffff-ffffffffffff",
  "name": "cool-ip",
  "created_at": "%m/%d/%Y, %H:%M:%S",
  "status": "",
  "address": "87.54.123.4"
}
```
### Body Attributes
#### `id`
**Type**: `string`
<br>  
**Description**:<br>
An uuid4 that identifies the elastic ip.
<br>
#### `name`
**Type**: `string`
<br>
**Description**:<br>
The name of the elastic ip.
<br>
#### `created_at`
**Type**: `string`
<br>
**Description**:<br>
The date and time when the elastic ip was created.
<br>
#### `status`
**Type**: `string`
<br>
**Description**:<br>
The status of the elastic ip.
<br>
#### `address`
**Type**: `string`
<br>
**Description**:<br>
The ip address assigned to the elastic ip.

### Async Response 
```json
{
  "service_id": "ffffffff-ffff-ffff-ffff-ffffffffffff",
  "poolingURL": "https://<meson_ip>:7770/api/v1.0/running/<elasticip_id>"
}
```
### Body Attributes
#### `service_id`
**Type**: `string`
<br>
**Description**:<br>
The unique identifier of the elastic ip on the cloud provider.
<br>

#### `poolingURL`
**Type**: `string`
<br>
**Description**:<br>
The URL to check the status of the request.