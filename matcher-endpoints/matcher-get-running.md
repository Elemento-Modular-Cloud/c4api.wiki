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

### `VM Object`
**Type**: `object description of a VM`
<br>
**Description**:<br>
A running machine of the given Client UID.

#### `uniqueID`
**Type**: `string`
<br>
**Description**:<br>
The unique identifier of the VM.

#### `authentication`
**Type**: `object`
<br>
**Description**:<br>
The authentication details of the VM. [View object definition](#authentication-object)

### `Authentication Object` 
**Type**: `object description of authentication`
<br>
**Description**:<br>
The authentication details of the VM.

#### `username`
**Type**: `string`
<br>
**Description**:<br>
The username on the VM OS.

#### `password`
**Type**: `string`
<br>
**Description**:<br>
The password of the VM OS.

#### `ssh-key`
**Type**: `string`
<br>
**Description**:<br>
The SSH key to access the VM.

### `req_json`
**Type**: `object`
<br>
**Description**:<br>
The JSON request used to create the VM. [View object definition](#req_json-object)

### `Req JSON Object`
**Type**: `object description of a VM request`
<br>
**Description**:<br>
The JSON request used to create the VM.

#### `slots`
**Type**: `integer`
<br>
**Description**:<br>
The number of CPU cores.

#### `overprovision`
**Type**: `boolean`
<br>
**Description**:<br>
The number of threads per core.

#### `allowSMT`
**Type**: `boolean`
<br>
**Description**:<br>
If SMT is enabled.

#### `arch`
**Type**: `array of strings`
<br>
**Description**:<br>
The architectures of the CPU.

#### `flags`
**Type**: `array of strings`
<br>
**Description**:<br>
The instruction sets of the CPU.

#### `ramsize`
**Type**: `integer`
<br>
**Description**:<br>
The RAM size in MB.

#### `reqECC`
**Type**: `boolean`
<br>
**Description**:<br>
If ECC is required.

#### `volumes`
**Type**: `array of volume objects`
<br>
**Description**:<br>
The volumes attached to the VM. [View storage documentation]()  # TODO add link

### `pcidevs`
**Type**: `object`
<br>
**Description**:<br>
The PCI devices attached to the VM. [View object definition](#pcidevs-object)

### `PCIDevs Object`
**Type**: `object description of PCI devices`
<br>
**Description**:<br>
The PCI devices attached to the VM.

#### `devices`
**Type**: `object`
<br>
**Description**:<br>
The PCI devices attached to the VM.
Described as {"manufacturer:model": number of devices}

#### `netdevs`
**Type**: `array of network objects`
<br>
**Description**:<br>
The network devices attached to the VM.

#### `os_family`
**Type**: `string`
<br>
**Description**:<br>
The OS family of the VM.
**Examples**:
- `"windows"`
- `"linux"`

#### `os_flavour`
**Type**: `string`
<br>
**Description**:<br>
The OS distribution of the VM.
**Examples**:
- `"windows11"`
- `"debian11"`

#### `vm_name`
**Type**: `string`
<br>
**Description**:<br>
The name of the VM.

#### `creation_date`
**Type**: `string`
<br>
**Description**:<br>
The date and time the VM was created.

#### `network_config`
**Type**: `object`
<br>
**Description**:<br>
The network configuration of the VM. [View object definition](#network-config-object)

### `Network Config Object`
**Type**: `object description of network configuration`
<br>
**Description**:<br>
The network configuration of the VM.

#### `ipv4`
**Type**: `string`
<br>
**Description**:<br>
The IPv4 address of the VM.

#### `ipv6`
**Type**: `string`
<br>
**Description**:<br>
The IPv6 address of the VM.

#### `mac`
**Type**: `string`
<br>
**Description**:<br>
The MAC address of the VM.

### `private_network_config`
**Type**: `array of network objects`
<br>
**Description**:<br>
The private network configuration of the VM. [View object definition](#network-config-object)

### `mesos`
**Type**: `object`
<br>
**Description**:<br>
The Mesos details of the VM. [View object definition](#mesos-object)

### `Mesos Object`
**Type**: `object description of Mesos details`
<br>
**Description**:<br>
The Mesos details of the VM.

#### `provider`
**Type**: `string`
<br>    
**Description**:<br>
The provider that creates the VM.

#### `price`
**Type**: `object`
<br>
**Description**:<br>
The price details of the VM. [View object definition](#price-object)

### `Price Object`
**Type**: `object description of price details`
<br>
**Description**:<br>
The price details of the VM.

#### `unit`
**Type**: `string`
<br>
**Description**:<br>
The currency of the price.

#### `hour`
**Type**: `float`
<br>
**Description**:<br>
The hourly price of the VM.

#### `month`
**Type**: `float`
<br>
**Description**:<br>
The monthly price of the VM.

