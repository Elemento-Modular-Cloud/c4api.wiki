# <span style="border-radius: 0.25rem; background-color: #F28E00; color: #fff; padding: 0.25rem 0.5rem;">GET</span> `/api/v1.0/statusjson`


Returns details in plain json format about the Meson.

## Request
*No request content*

## Response
A json containing the provider, supported services and OSes, with supported machine configuration ranges.

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
{
  "provider": "PROVIDER",
  "services": [
    "service1",
    "service2",
    "...",
    "serviceN"
  ],
  "os": [
    {
      "name": "Debian",
      "iso-template": {
        "family": "linux",
        "flavour": "debian"
      },
      "versions": [
        "11", "12", "13"
      ]
    },
    {
      "name": "Windows 10",
      "iso-template": {
        "family": "windows",
        "flavour": "windows10"
      }
    },
    {
      "name": "Windows Server 2022",
      "iso-template": {
        "family": "windows",
        "flavour": "windowssrv2022"
      }
    }
  ],
  "cpu": {
    "cores": [1, 2, 4, 8, 16, 32]
  },
  "memory": {
    "sizes": [512, 1024, 2048, 4096, 8192]
  }
}
```
### Body Attributes
#### Provider
**Type**: `string`
<br>
**Description**:<br>
The Meson's provider

#### Services
**Type**: `array of strings`
<br>
**Description**:<br>
A list of supported services. Can be empty.

#### os 
**Type**: `array of JSON objects`
<br>
**Description**:<br>
A list of supported OS configurations. The objects must contain the `iso-template` object with matching definitions with 
the ones inside the [](https://github.com/Elemento-Modular-Cloud/iso-templates)

#### cpu
**Type**: `JSON Object`
<br>
**Description**:<br>
An object containing all supported characteristics of CPU, in a set of key-value pairs where the value is a list of supported 
values for the matching `POST /register` request attribute.

#### memory
**Type**: `JSON Object`
<br>
**Description**:<br>
An object containing all supported memory sizes and attributes, in a set of key-value pairs where the value is a list of supported
values for the matching `POST /register` request attribute.
