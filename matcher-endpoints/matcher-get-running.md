<svg width="128" height="64" viewBox="0 0 128 64" fill="none" xmlns="http://www.w3.org/2000/svg">
<rect width="128" height="64" rx="16" fill="#F28E00"/>
<path d="M38.4636 46.44C36.3836 46.44 34.4503 46.08 32.6636 45.36C30.8769 44.6133 29.3036 43.5867 27.9436 42.28C26.5836 40.9467 25.5169 39.4133 24.7436 37.68C23.9969 35.92 23.6236 34.0267 23.6236 32C23.6236 29.9733 23.9969 28.0933 24.7436 26.36C25.5169 24.6 26.5703 23.0667 27.9036 21.76C29.2369 20.4267 30.7969 19.4 32.5836 18.68C34.3969 17.9333 36.3303 17.56 38.3836 17.56C40.7036 17.56 42.8903 18.0267 44.9436 18.96C46.9969 19.8667 48.6903 21.1467 50.0236 22.8L45.9836 26.52C45.0236 25.32 43.8903 24.4133 42.5836 23.8C41.2769 23.1867 39.8769 22.88 38.3836 22.88C37.1303 22.88 35.9703 23.12 34.9036 23.6C33.8369 24.0533 32.9036 24.6933 32.1036 25.52C31.3036 26.32 30.6769 27.28 30.2236 28.4C29.7969 29.4933 29.5836 30.6933 29.5836 32C29.5836 33.3067 29.8103 34.52 30.2636 35.64C30.7169 36.76 31.3436 37.7333 32.1436 38.56C32.9703 39.36 33.9169 40 34.9836 40.48C36.0769 40.9333 37.2636 41.16 38.5436 41.16C39.8769 41.16 41.0769 40.92 42.1436 40.44C43.2103 39.9333 44.1036 39.24 44.8236 38.36C45.5703 37.4533 46.0636 36.44 46.3036 35.32H38.0236V30.28H52.5036V32.04C52.5036 34.12 52.1436 36.04 51.4236 37.8C50.7303 39.5333 49.7569 41.0533 48.5036 42.36C47.2503 43.64 45.7703 44.64 44.0636 45.36C42.3569 46.08 40.4903 46.44 38.4636 46.44Z" fill="white"/>
<path d="M56.4614 46V18H77.9814V23.04H62.2614V29.44H72.6214V34.32H62.2614V40.96H78.1414V46H56.4614Z" fill="white"/>
<path d="M89.8827 46V23.12H80.4427V18H105.083V23.12H95.6827V46H89.8827Z" fill="white"/>
</svg>

# `/api/v1.0/running`
Get all running virtual machines of a given client.

<svg>

</svg>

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

