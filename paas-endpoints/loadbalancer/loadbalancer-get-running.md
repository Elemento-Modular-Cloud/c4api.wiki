# *GET* `/api/v1.0/loadbalancer/running`
Retrieve all running load balancer instances of a given client.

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
A list of all load balancer instances of the given client.

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
{
  "loadbalancer": [
    {
      "id": "ffffffff-ffff-ffff-ffff-ffffffffffff",
      "name": "new-loadbalancer",
      "dhcp": false,
      "ip": "87.54.33.6",
      "balanced_machines": ["ffffffff-ffff-ffff-ffff-ffffffffffff", "ffffffff-ffff-ffff-ffff-ffffffffffff",...],
      "client_uid": "ffffffff-ffff-ffff-ffff-ffffffffffff"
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
The name of the load balancer.
<br>
#### `dhcp`
**Type**: `boolean`
<br>
**Description**:<br>
If the load balancer assigns ip addresses via dhcp.
<br>
#### `ip`
**Type**: `string`
<br>
**Description**:<br>
The ip of the load balancer.
<br>
#### `balanced_machines`
**Type**: `array`
<br>
**Description**:<br>
The list of uuid of the machines balanced.
<br>
#### `client_uid`
**Type**: `string`
<br>
**Description**:<br>
The unique identifier of the client.