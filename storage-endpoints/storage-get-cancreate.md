# *GET* `/api/v1.0/cancreate`
Check if the volume configuration can be created on the cloud provider.

## Request

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
The same body as [[create|storage-post-create]].

## Response
Brief description.

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
{
  "address":"http://IPADD:7777",
  "cancreate": true,
  "price":{
    "unit": "EUR",
    "hourly": 0.01,
    "monthly": 0.01
  }
}
```
### Body Attributes
#### `address`
**Type**: `string`
<br>
**Description**:<br>
The root url of the Meson.
<br>
#### `cancreate`
**Type**: `boolean`
<br>
**Description**:<br>
Whether the volume can be created.
<br>
#### `price`
**Type**: `object`
<br>
**Description**:<br>
The price of the volume.
<br>
**Attributes**:
- `unit`:
  - **Type**: `string`
  - **Description**: The currency unit.
- `hourly`:
  - **Type**: `number`
  - **Description**: The hourly price.
- `monthly`:
  - **Type**: `number`
  - **Description**: The monthly price.