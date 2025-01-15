# *GET* `/api/v1.0/kaas/running`
Retrieve all running Kubernetes clusters of a given client.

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
A list of all Kubernetes clusters of the given client.

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
{
  "kaas": [
    {
      The create response object
    },
    ...
  ]
}
```
Same as the [[create endpoint response|kaas-post-create]].