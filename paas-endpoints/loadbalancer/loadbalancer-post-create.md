# *POST* `/api/v1.0/loadbalancer/create`
Creates a new load balancer on the cloud provider.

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
    "client_uid": "ffffffff-ffff-ffff-ffff-ffffffffffff",
    "req":{
        "name": "test",
        "dhcp": true,
        "balanced_machines": ["ffffffff-ffff-ffff-ffff-ffffffffffff", "ffffffff-ffff-ffff-ffff-ffffffffffff",...] 
    }
}
```
### Body Attributes
#### `client_uid`
**Type**: `string`
<br>
**Description**:<br>
The unique identifier of the client.
<br>
#### `req`
**Type**: `object`
<br>
**Description**:<br>
The request object.
<br>
**Attributes**:
- `name`:
  - **Type**: `string`
  - **Description**: The name of the load balancer.
- `dhcp`:
  - **Type**: `boolean`
  - **Description**: If the load balancer assigns ip addresses via dhcp.
- 'balanced_machines':
  - **Type**: `array`
  - **Description**: The list of uuid of the machines to balance.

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
  "name": "new-loadbalancer",
  "dhcp": false,
  "ip": "87.54.33.6",
  "balanced_machines": ["ffffffff-ffff-ffff-ffff-ffffffffffff", "ffffffff-ffff-ffff-ffff-ffffffffffff",...],
  "client_uid": "ffffffff-ffff-ffff-ffff-ffffffffffff"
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
The name of the bucket.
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

### Async Response 
```json
{
  "service_id": "ffffffff-ffff-ffff-ffff-ffffffffffff",
  "poolingURL": "https://<meson_ip>:7770/api/v1.0/running/<loadbalancer_id>"
}
```
### Body Attributes
#### `service_id`
**Type**: `string`
<br>
**Description**:<br>
The unique identifier of the load balancer on the cloud provider.
<br>

#### `poolingURL`
**Type**: `string`
<br>
**Description**:<br>
The URL to check the status of the request.