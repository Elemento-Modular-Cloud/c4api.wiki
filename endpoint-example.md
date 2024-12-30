# *GET|POST|PUT|DELETE* `/endpoint/path`
Brief description.

## Request
Brief description. Put nothing more than a `*No request content*`

### Headers
| Header         | Value                                               |
|----------------|-----------------------------------------------------|
| header-example | example-value1; example-value2; ...; example-valuen |
| example-header | write a description                                 |

### Body
If present put example structure, otherwise `*no body*`
```json
{
  "teapot": true,
  "status": 418,
  "error": {
    "message": "Ain't gonna brew no coffee",
    "stacktrace": "..."
  }
}
```
### Body Attributes
#### `teapot`
**Type**: `boolean`
<br>
**Description**:<br>
A brief description of the attribute.
<br>
**Examples**:
- `true`
- `false`
#### `status`
**Type**: `integer`
<br>
**Description**:<br>
A brief description of the attribute.
<br>
**Examples**:
- `200`
- `418`
#### `error`
**Type**: `object`
<br>
**Description**:<br>
A brief description of the attribute.
<br>
**Attributes**:
- `message`:
  - **Type**: `string`
  - **Description**: A brief description of the attribute.
- `stacktrace`:
  - **Type**: `string`
  - **Description**: A brief description of the attribute.



## Response
Brief description.

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
{
  "teapot": true,
  "status": 418,
  "error": "Ain't gonna brew no coffee"
}
```
### Body Attributes
#### `teapot`
**Type**: `boolean`
<br>
**Description**:<br>
A brief description of the attribute.
<br>
**Examples**:
- `true`
- `false`
...
