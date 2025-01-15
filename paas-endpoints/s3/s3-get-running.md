# *GET* `/api/v1.0/s3/running`
Retrieve all running S3 instances of a given client.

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
A list of all S3 instances of the given client.

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
{
  "s3":[
    {
      "id": "ffffffff-ffff-ffff-ffff-ffffffffffff",
      "name": "s3test",
      "region": "eu-central-2",
      "size": 1,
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
An uuid4 that identifies the bucket.
<br>
#### `name`
**Type**: `string`
<br>
**Description**:<br>
The name of the bucket.
<br>
#### `region`
**Type**: `string`
<br>
**Description**:<br>
The region of the bucket.
<br>
#### `size`
**Type**: `integer`
<br>
**Description**:<br>
The size of the bucket in GB.
<br>
#### `client_uid`
**Type**: `string`
<br>
**Description**:<br>
The unique identifier of the client.