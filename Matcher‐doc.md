# Elemento Matcher Doc

The matcher is the component of the Meson that create, list and delete virtual machines of a given provider.

## Endpoints

### GET /api/v1.0/status
Returns a string serialized file with all the machine running in the data center, from every client

### GET /api/v1.0/statusjson
Returns a json with all the machine running in the data center, from every client

### GET /api/v1.0/running/<vm_uid>
It's used for async create requests. 
Returns 200 and the create response if the machine has been created.
Returns 404 if the machines in still in creation.

### GET /api/v1.0/running
Shows all the client's running servers.

#### REQUEST:

```json
    {
        "client_uid": "string"
    }
```

| Field      | Description              | Type   |
|------------|--------------------------|--------|
| client_uid | The client uid           | string |

#### RESPONSE:
```json
    {
        "vms":[
            {
             "uniqueID": "ffffffffffffffffffffffffffffffff",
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
             "xml": "<domain></domain>",
          },
        ]
    }
```

### POST /api/v1.0/register
create a new server in the selected data center
It starts the billing.
#### REQUEST:

```json
    {
         "client_uid": "ffffffffffffffffffffffffffffffff",
         "vm_name": "FantasticVM",
         "volumes": [
            {
               "bootable": false,
               "creatorID": "ffffffffffffffffff",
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
               "vid": "ffffffffffffffffffffffffffffffff"
            },
            {
               "creatorID": "ffffffffffffffffff",
               "name": "volume",
               "bootable": false,
               "private": false,
               "readonly": false,
               "shareable": false,
               "size": 125.0
            }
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
               "requireECC": 0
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

| Field                    | Description                               | Type   |
|--------------------------|-------------------------------------------|--------|
| client_uid               | The client uid                            | string |
| vm_name                  | The name of the server                    | string |
| volumes                  | The volumes of the server                 | list   |
| authentication           | The authentication of the server          | dict   |
| autentication.username   | The username of the server                | string |
| autentication.password   | The password of the server                | string |
| autentication.ssh-key    | The ssh-key on the server                 | string |
| req                      | The requirements of the server            | dict   |
| req.cpu                  | The cpu requirements                      | dict   |
| req.cpu.slots            | The number of cores                       | int    |
| req.cpu.fullPhysical     | if the server is full physical            | bool   |
| req.cpu.maxOverprovision | The max overprovision                     | int    |
| req.cpu.min_frequency    | The min frequency                         | string |
| req.cpu.arch             | The architecture                          | list   |
| req.cpu.flags            | The instruction set                       | list   |
| req.mem                  | The memory requirements                   | dict   |
| req.mem.capacity         | The memory capacity in MB                 | int    |
| req.mem.requireECC       | If the memory requires ECC                | int    |
| req.pci                  | The pci requirements                      | dict   |
| req.pci.devices          | The required devices (model, number ecc.) | dict   |
| req.misc                 | The os requirements                       | dict   |
| req.misc.os_family       | The os family (Linux, windows)            | string |
| req.misc.os_flavour      | The os distribution                       | string |
| req.misc.manufacturer    | The manufacturer                          | string |

#### RESPONSE:
```json
    {
       "registered": true,
       "uniqueID": "ffffffffffffffffffffffffffffffff",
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
            }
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
                },
            ]
         },
       "xml": ""
      }
```

### GET /api/v1.0/canallocate
Check if the client can allocate a new server and responses with instance prices.

#### REQUEST:
Like register request.

#### RESPONSE:
```json
    {
       "canallocate": true
       "price": {
          "unit": "EUR",
          "hourly": 0.1,
          "monthly": 10.0
       }
    }
```

| Field       | Description              | Type |
| ----------- | ------------------------ | ------ |
| canallocate | if the vm can be created | bool   |
| price       | pricing of the vm        | dict   |
| unit        | the currency             | string |
| hourly      | price hourly             | float  | 
| montly      | price monthly            | float  | 

### DELETE /api/v1.0/unregister
Delete a server and stop billing.

#### REQUEST:
```json
    {
        "client_uid": "",
        "vm_uid": ""
    }
```
| Field      | Description    | Type   |
|------------|----------------|--------|
| client_uid | The client uid | string |
| vm_uid     | The vm uid     | string |

#### RESPONSE: 
```json
{"deleted" true}
```
