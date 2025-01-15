# *GET* `/api/v1.0/elasticip/running`
Retrieve all running elastic ip instances of a given client.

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
The unique identifier of the client.

## Response
A list of all elastic ip instances of the given client.

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
{
  "elasticip": [
    {
      "id": "ffffffff-ffff-ffff-ffff-ffffffffffff",
      "name": "cool-ip",
      "created_at": "%m/%d/%Y, %H:%M:%S",
      "status": "",
      "address": "87.54.123.4"
    },
    ...
  ]
}
```
### Body Attributes
#### `id`
**Type**: `string`
<br>
**Description**:<br>
An uuid4 that identifies the load balancer.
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
The date and time when the elastic ip was created, with the format %m/%d/%Y, %H:%M:%S.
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
The ip address of the elastic ip.
<br>