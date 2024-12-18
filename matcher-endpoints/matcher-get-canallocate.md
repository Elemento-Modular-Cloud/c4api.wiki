# *GET* `/api/v1.0/canallocate`
Check if a register config is valid to be allocated on the cloud provider.

## Request

### Headers
| Header         | Value               |
|----------------|---------------------|
| content-type   | application-json    |

### Body
Same as the register body, that can be found [here](Elemento-Modular-Cloud/elemento-monorepo-meson/wiki/matcher-post-register.md).


## Response

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
{
  "canallocate": true,
  "price": {
    "unit": "EUR",
    "hourly": 0.1,
    "monthly": 10.0
  }
}
```
### Body Attributes
#### `canallocate`
**Type**: `boolean`
<br>
**Description**:<br>
If the configuration can be allocated on the cloud provider.
<br>
### `price`
**Type**: `object`
<br>
**Description**:<br>
The price of the configuration.
#### `unit`
**Type**: `string`
<br>
**Description**:<br>
The currency unit.
#### `hourly`
**Type**: `number`
<br>
**Description**:<br>
The hourly price of the configuration.
#### `monthly`
**Type**: `number`
<br>
**Description**:<br>
The monthly price of the configuration.

