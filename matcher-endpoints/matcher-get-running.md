# <div style="display: flex; flex-flow: row; align-items: center;"><div style="border-radius: 0.25rem; background-color: #F28E00; color: #fff; padding: 0.25rem 0.5rem; margin-right: 1rem;">GET</div>`/api/v1.0/running`</div>
Get all running virtual machines of a given client.

## Request

### Headers
| Header         | Value               |
|----------------|---------------------|
| content-type   | application/json    |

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
<br>
**Examples**:
- `"ffffffff-ffff-ffff-ffff-ffffffffffff"`


## Response

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body
```json
{
    "vms":[
        {
         "uniqueID": "ffffffff-ffff-ffff-ffff-ffffffffffff",
         "authentication": {
            "username": "Elemento user",
            "password": "Elemento4242",
            "ssh-key": "ssh-rsa"
         },
         "req_json": {
              "slots": 2,
              "overprovision": true,
              "allowSMT": true,
              "arch": ["X86_64"],
              "flags": ["sse2"],
              "ramsize": 10000,
              "reqECC": true,
              "volumes": [
                  {
                    "creatorID": "ffffffffffffffffffffffffffffffff",
                    "name": "a",
                    "private": false,
                    "bootable": false,
                    "readonly": false,
                    "shareable": false,
                    "size": 50000000000,
                    "volumeID": "fffffffffffffffffffffff"
                  }
              ],
              "pcidevs": {
                 "devices": {
                             "10de:0040": 1,
                             "1002:1308": 1
                             }
              },
              "netdevs": [],
              "os_family": "windows",
              "os_flavour": "windows11",
              "vm_name": "11",
              "creation_date": "%m/%d/%Y, %H:%M:%S",
              "network_config": {
                 "ipv4": "0.0.0.0",
                 "ipv6": "0::0",
                 "mac": "00:00:00:00:00:00"
              },
              "private_network_config": [
                  {
                     "ipv4": "0.0.0.0",
                     "ipv6": "0::0",
                     "mac": "00:00:00:00:00:00"
                  }
             ]
         },
         "mesos": {
            "provider":"GOOGLE",
            "price": {
                  "unit": "EUR",
                  "hour": 0.001,
                  "month": 0.01
            }
         },
         "xml": "<domain></domain>"
      }
    ]
}
```
### Body Attributes
#### `vms`
**Type**: `array of VM objects`
<br>
**Description**:<br>
The list of running machines for the given Client UID. [View object definition](#vm-object)

#### VM Object
**Type**: `object description of a VM`
<br>
**Description**:<br>
A running machine of the given Client UID. [View object definition](#vm-object)
