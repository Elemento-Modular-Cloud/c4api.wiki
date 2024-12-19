# *POST* `/api/v1.0/register`
Creates a virtual machine on the cloud provider.

## Request

### Headers
| Header         | Value            |
|----------------|------------------|
| content-type   | application/json |
| async          | bool             |

**NOTE**: The `async` header is optional. If set to `true`,
the request will be processed asynchronously and the response will contain a `poolingURL`
with the URL to check the status of the request.
If set to `false`, the request will be processed synchronously and the response will contain the result of the request.

### Body

```json
{
    "client_uid": "ffffffff-ffff-ffff-ffff-ffffffffffff",
    "vm_name": "FantasticVM",
    "volumes": [
        {
           "bootable": false,
           "creatorID": "ffffffff-ffff-ffff-ffff-ffffffffffff",
           "name": "volume",
           "nservers": 1,
           "own": true,
           "private": false,
           "readonly": false,
           "server": "0.0.0.0",
           "servers": ["http://0.0.0.0:7772"],
           "serverurl": "http://0.0.0.0:7772",
           "shareable": false,
           "size": 125.0,
           "vid": "ffffffff-ffff-ffff-ffff-ffffffffffff"
        },
        {
           "creatorID": "ffffffff-ffff-ffff-ffff-ffffffffffff",
           "name": "volume",
           "bootable": false,
           "private": false,
           "readonly": false,
           "shareable": false,
           "size": 125.0
        },
        ...
    ],
    "authentication": {
        "username": "Elemento user",
        "password": "Elemento4242",
        "ssh-key": "ssh-rsa"
    },
    "req":{
        "cpu": {
           "slots": 2,
           "fullPhysical": true,
           "maxOverprovision": 1,
           "min_frequency": "0.5",
           "arch": [
                 "X86_64"
           ],
           "flags": []
        },
        "mem": {
           "capacity": 4096,
           "requireECC": false
        },
        "pci": {
           "devices": {"10de:0040":1,"1002:1308":1}
        },
        "misc": {
           "os_family": "linux",
           "os_flavour": "debian",
           "manufacturer": "Any"
        }
    }
}
```
### Body Attributes
#### `client_uid`
**Type**: `string`
<br>
**Description**:<br>
A uuid4 that identify the client.
<br>

#### `vm_name`
**Type**: `string`
<br>
**Description**:<br>
The name of the virtual machine given by the user.

#### `volumes`
**Type**: `array`
<br>
**Description**:<br>
An array of volumes that will be attached to the virtual machine.
The volume object is available [here](storage-post-create).
If the volume is given with the vid attribute it already exists,
otherwise it must be created.

#### `authentication`
**Type**: `object`
<br>
**Description**:<br>
The authentication object that contains the credentials to access the virtual machine. [view authentication object](#Authentication-Object)

### `Authentication Object`
**Type**: `object`
<br>
**Attributes**:
- `username`:
  - **Type**: `string`
  - **Description**: The username to access the virtual machine.
- `password`:
  - **Type**: `string`
  - **Description**: The password to access the virtual machine.
- `ssh-key
  - **Type**: `string`
  - **Description**: The ssh key to access the virtual machine.

### `req`
**Type**: `object`
<br>
**Description**:<br>
The request object that contains the requirements of the virtual machine. [view req object](#Req-Object)

### `Req Object`
**Type**: `object`
<br>
**Attributes**:
- `cpu`:
  - **Type**: `object`
  - **Description**: The cpu requirements of the virtual machine.
  - **Attributes**:
    - `slots`:
      - **Type**: `integer`
      - **Description**: The number of cores of the cpu.
    - `fullPhysical`:
      - **Type**: `boolean`
      - **Description**: If the cpu is full physical.
    - `maxOverprovision`:
      - **Type**: `integer`
      - **Description**: The max number of threads per core.
    - `min_frequency`:
      - **Type**: `string`
      - **Description**: The minimum frequency of the cpu.
    - `arch`:
      - **Type**: `array`
      - **Description**: The architectures of the cpu.
    - `flags`:
      - **Type**: `array`
      - **Description**: The instruction set of the cpu.

- `mem`: 
  - **Type**: `object`
  - **Description**: The memory requirements of the virtual machine.
  - **Attributes**:
    - `capacity`:
      - **Type**: `integer`
      - **Description**: The capacity of the memory.
    - `requireECC`:
      - **Type**: `boolean`
      - **Description**: If the memory requires ECC.

- `pci`:
   - **Type**: `object`
   - **Description**: The pci requirements of the virtual machine.
   To have more information about the pci devices see [here](https://github.com/Elemento-Modular-Cloud/elemento-pciid-mapper). 
   - **Attributes**:
     - `devices`:
       - **Type**: `object`
       - **Description**: The devices that will be attached to the virtual machine.
       It's formatted like `{"vendor:model":number_of_devices}`.
- `misc`:
   - **Type**: `object`
   - **Description**: The miscellaneous requirements of the virtual machine.
   - **Attributes**:
     - `os_family`:
       - **Type**: `string`
       - **Description**: The family of the operating system.
       - **Example**: `linux`, `windows`.
     - `os_flavour`:
       - **Type**: `string`
       - **Description**: The flavour of the operating system.
       - **Example**: `debian11`, `windows10`.
     - `manufacturer`:
       - **Type**: `string`
       - **Description**: The manufacturer of the operating system.

## Response
The created virtual machine with the correct configuration.

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body

### Async Response 
```json
{
  "vm_uid": "ffffffff-ffff-ffff-ffff-ffffffffffff",
  "poolingURL": "https://<meson_ip>:7777/api/v1.0/running/<vm_uid>"
}
```
### Body Attributes
#### `vm_uid`
**Type**: `string`
<br>
**Description**:<br>
The unique identifier of the virtual machine on the cloud provider.
<br>

#### `poolingURL`
**Type**: `string`
<br>
**Description**:<br>
The URL to check the status of the request.

### Sync Response
```json
{
   "registered": true,
   "uniqueID": "ffffffff-ffff-ffff-ffff-ffffffffffff",
   "authentication": {
      "username": "Elemento user",
      "password": "Elemento4242",
      "ssh-key": "ssh-rsa"
   },
   "req_json":{
        "slots": 2,
        "overprovision": 2,
        "allowSMT": true,
        "arch": ["X86_64"],
        "flags": ["sse2"],
        "ramsize": 10000,
        "reqECC": true,
        "volumes": [],
        "pcidevs":{
           "devices": {"10de:0040":1,"1002:1308":1}
        },
        "netdevs": [],
        "os_family": "windows",
        "os_flavour": "windows11",
        "vm_name": "11",
        "creation_date": "%m/%d/%Y, %H:%M:%S",
        "network_config": {
           "ipv4": "0.0.0.0",
           "ipv6": "0::0",
           "mac": "00:00:00:00"
        },
        "private_network_config": [
            {
               "ipv4": "0.0.0.0",
               "ipv6": "0::0",
               "mac": "00:00:00:00"
            }
        ]
     },
   "xml": ""
}
```

### Body Attributes
#### `registered`
**Type**: `boolean`
<br>
**Description**:<br>
If the virtual machine was successfully created.

#### `uniqueID`
**Type**: `string`
<br>
**Description**:<br>
The uuid4 that identify the virtual machine on the cloud provider.

#### `authentication`
**Type**: `object`
<br>
**Description**:<br>
The authentication object that contains the credentials to access the virtual machine.
**Attributes**:
- `username`:
  - **Type**: `string`
  - **Description**: The username to access the virtual machine.
- `password`:
  - **Type**: `string`
  - **Description**: The password to access the virtual machine.
- `ssh-key
  - **Type**: `string`
  - **Description**: The ssh key to access the virtual machine.

#### `req_json`
**Type**: `object`
<br>
**Description**:<br>
The request object that contains the requirements of the virtual machine.
**Attributes**:
- `slots`:
  - **Type**: `integer`
  - **Description**: The number of CPU cores.
- `overprovision`:
  - **Type**: `boolean`
  - **Description**: The number of threads per core.
- `allowSMT`:
- **Type**: `boolean`
  - **Description**: If SMT is enabled.
- `arch`:
  - **Type**: `array`
  - **Description**: The architectures of the CPU.
- `flags`:
  - **Type**: `array`
  - **Description**: The instruction sets of the CPU.
- `ramsize`:
  - **Type**: `integer`
  - **Description**: The RAM size in MB.
- `reqECC`:
  - **Type**: `boolean`
  - **Description**: If ECC is required.
- `volumes`:
  - **Type**: `array of volume objects`
  - **Description**: The volumes attached to the VM. [View storage documentation](storage-post-create)
- `pcidevs`:
  - **Type**: `object`
  - **Description**: The PCI devices attached to the VM.
  - **Attributes**:
    - `devices`:
      - **Type**: `object`
      - **Description**: The PCI devices attached to the VM. 
      The object is described as {"manufacturer:model": number of devices}
- `netdevs`:
  - **Type**: `array of network objects`
  - **Description**: The network devices attached to the VM.
- `os_family`:
  - **Type**: `string`
  - **Description**: The OS family of the VM.
  - **Examples**:
    - `"windows"`
    - `"linux"`
- `os_flavour`:
  - **Type**: `string`
  - **Description**: The OS distribution of the VM.
  - **Examples**:
    - `"windows11"`
    - `"debian11"`
- `vm_name`:
  - **Type**: `string`
  - **Description**: The name of the VM.
- `creation_date`:
  - **Type**: `string`
  - **Description**: The date and time the VM was created. 
    It's formatted like `%m/%d/%Y, %H:%M:%S`.
- `network_config`:
  - **Type**: `object`
  - **Description**: The network configuration of the VM.
  - **Attributes**:
    - `ipv4`:
      - **Type**: `string`
      - **Description**: The IPv4 address of the VM.
    - `ipv6`:
      - **Type**: `string`
      - **Description**: The IPv6 address of the VM.
    - `mac`:
      - **Type**: `string`
      - **Description**: The MAC address of the VM.
- `private_network_config`:
  - **Type**: `array of network objects`
  - **Description**: The private network configuration of the VM.
  - **Attributes**: Same as `network_config`.