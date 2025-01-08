# *POST* `/api/v1.0/kaas/create`
Creates a new kubernetes cluster on the cloud provider.

## Request

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |
| Async        | boolean          |

**NOTE**: The `async` header is optional. If set to `true`,
the request will be processed asynchronously and the response will contain a `poolingURL`
with the URL to check the status of the request.
If set to `false`, the request will be processed synchronously and the response will contain the result of the request.

### Body
```json
{
"client_uid": "ffffffff-ffff-ffff-ffff-ffffffffffff",
  "req": {
    "name": "kaas-test",
    "metadata": {},
    "nodepool": [
       {
         "autoscale": false,
         "desired_nodes": 3,
         "max_nodes": 3,
         "min_nodes": 3,
         "specs": {
           "cpu": 1,
           "ram": 2048,
           "storage": 10,
           "gpu": 0
         },
         "billing": "MONTHLY",
         "pool_name": "kaas-test-pool-1"
       },
       ...
    ],
    "nodes_subnet": {
      "dhcp": true,
      "network": "192.168.1.0/24",
      "start_address": "192.168.1.0",
      "last_address": "192.168.1.24",
      "subnet_netmask": "255.255.255.0"
    },
    "update_policy": "ALWAYS_UPDATE",
    "maintenance_policy": {
      "start_time": "01:01:01",
      "day_of_the_week": "sun"
    },
    "kubernetes_version": "1.29.4"
  },
  "provider": "elementoprovider"
}
```
### Body Attributes
#### `client_uid`
**Type**: `string`
<br>
**Description**:<br>
The unique identifier of the client.
<br>
#### `req`
**Type**: `object`
<br>
**Description**:<br>
The request object.
<br>
**Attributes**:
- `name`:
  - **Type**: `string`
  - **Description**: The name of the bucket.
- `metadata`:
  - **Type**: `object`
  - **Description**: Any metadata of the cluster.
- `nodepool`:
  - **Type**: `array`
  - **Description**: The node pools of the cluster.
  - **Attributes**:
    - `autoscale`:
      - **Type**: `boolean`
      - **Description**: If the node pool can autoscale.
    - `desired_nodes`:
      - **Type**: `integer`
      - **Description**: The desired number of nodes, at least **three**.
    - `max_nodes`:
      - **Type**: `integer`
      - **Description**: The maximum number of nodes, at least *+three**.
    - `min_nodes`:
      - **Type**: `integer`
      - **Description**: The minimum number of nodes, at least **three**.
    - `specs`:
    - **Type**: `object`
    - **Description**: The specifications of the node pool.
    - **Attributes**:
      - `cpu`:
        - **Type**: `integer`
        - **Description**: The number of cores of every node.
      - `ram`:
        - **Type**: `integer`
        - **Description**: The amount of RAM in MB of every node.
      - `storage`:
        - **Type**: `integer`
        - **Description**: The amount of storage in GB of every node.
      - `gpu`:
        - **Type**: `integer`
        - **Description**: The number of GPUs of every node.
    - `billing`:
      - **Type**: `string`
      - **Description**: The billing policy of the node pool, can be selected between HOURLY, DAILY, WEEKLY, MONTHLY, YEARLY.
    - `pool_name`:
      - **Type**: `string`
      - **Description**: The name of the node pool.
- `nodes_subnet`:
- **Type**: `object`
- **Description**: The subnet used for the connection between the nodes.
- **Attributes**:
  - `dhcp`:
    - **Type**: `boolean`
    - **Description**: If the subnet uses DHCP.
  - `network`:
    - **Type**: `string`
    - **Description**: The network IP address of the subnet.
  - `start_address`:
    - **Type**: `string`
    - **Description**: The start IP address of the subnet.
  - `last_address`:
    - **Type**: `string`
    - **Description**: The last IP address of the subnet.
  - `subnet_netmask`:
    - **Type**: `string`
    - **Description**: The netmask of the subnet.
- `update_policy`:
  - **Type**: `string`
  - **Description**: The update policy of the cluster, can be selected between ALWAYS_UPDATE, MINIMAL_DOWNTIME, NEVER_UPDATE.
- `maintenance_policy`:
- **Type**: `object`
- **Description**: The maintenance policy of the cluster.
- **Attributes**:
  - `start_time`:
    - **Type**: `string`
    - **Description**: The time of the day when the maintenance starts, **%h:%m:%s**.
  - `day_of_the_week`:
    - **Type**: `string`
    - **Description**: The day of the week when the maintenance starts, it is indicated by the first three letter of the day.
- `kubernetes_version`:
  - **Type**: `string`
  - **Description**: The version of kubernetes of the cluster.
#### `provider`
**Type**: `string`
<br>
**Description**:<br>
The cloud provider where the cluster will be created.

## Response

### Headers
| Header       | Value            |
|--------------|------------------|
| content-type | application/json |

### Body

### Synchronous Response
```json
{
  "status": "string",
  "id": "ffffffff-ffff-ffff-ffff-ffffffffffff",
  "name": "kaas-test",
  "url": "string",
  "metadata": {},
  "nodepool": [
    {
      "pool_name": "test-pool",
      "autoscale": false,
      "number_of_nodes": 3,
      "max_nodes": 3,
      "min_nodes": 3,
      "specs": {
        "cpu": 2,
        "ram": 2048,
        "storage": 100,
        "gpu": 0
      }
    }
  ],
  "billing": "MONTHLY",
  "networking": {
    "pod_cidr": "string",
    "node_cidr": "string",
    "ip_pool": [
      {
        "dhcp": false,
        "netmask": "255.255.255.0",
        "start_address": "192.168.0.1",
        "last_address": "192.168.0.250"
      }
    ]
  },
  "update_policy": "NEVER_UPDATE",
  "maintenance_policy": {
    "start_time": "01:00:00",
    "day_of_the_week": "sun"
  },
  "kubernetes_version": "1.29.4",
  "created_at": "%m/%d/%Y, %H:%M:%S",
  "kubeconfig": "string"
}
```
### Body Attributes
#### `status`
**Type**: `string`
<br>
**Description**:<br>
The status of the cluster.
<br>
#### `id`
**Type**: `string`
<br>
**Description**:<br>
The unique identifier of the cluster on the cloud provider.
<br>
#### `name`
**Type**: `string`
<br>
**Description**:<br>
The name of the cluster.
<br>
#### `url`
**Type**: `string`
<br>
**Description**:<br>
The URL to access the cluster.
<br>
#### `metadata`
**Type**: `object`
<br>
**Description**:<br>
Any metadata of the cluster.
<br>
#### `nodepool`
**Type**: `array`
<br>
**Description**:<br>
The node pools of the cluster.
**Attributes**:
- `pool_name`:
  - **Type**: `string`
  - **Description**: The name of the node pool.
- `autoscale`:
  - **Type**: `boolean`
  - **Description**: If the node pool can autoscale.
- `number_of_nodes`:
  - **Type**: `integer`
  - **Description**: The number of nodes, at least **three**.
- `max_nodes`:
  - **Type**: `integer`
  - **Description**: The maximum number of nodes, at least *+three**.
- `min_nodes`:
  - **Type**: `integer`
  - **Description**: The minimum number of nodes, at least **three**.
- `specs`:
- **Type**: `object`
- **Description**: The specifications of the node pool.
- **Attributes**:
  - `cpu`:
    - **Type**: `integer`
    - **Description**: The number of cores of every node.
  - `ram`:
    - **Type**: `integer`
    - **Description**: The amount of RAM in MB of every node.
  - `storage`:
    - **Type**: `integer`
    - **Description**: The amount of storage in GB of every node.
  - `gpu`:
    - **Type**: `integer`
    - **Description**: The number of GPUs of every node.
#### `billing`
**Type**: `string`
<br>
**Description**:<br>
THe billing policy of the node pool.
<br>
#### `networking`
**Type**: `object`
<br>
**Description**:<br>
The networking of the cluster.
**Attributes**:
- `pod_cidr`:
  - **Type**: `string`
  - **Description**: The CIDR of the node pool.
- `node_cidr`:
  - **Type**: `string`
  - **Description**: The CIDR of the node pool.
- `ip_pool`:
  - **Type**: `array`
  - **Description**: The IP pool of the cluster.
  - **Attributes**:
    - `dhcp`:
      - **Type**: `boolean`
      - **Description**: If the IP pool uses DHCP.
    - `netmask`:
      - **Type**: `string`
      - **Description**: The netmask of the IP pool.
    - `start_address`:
      - **Type**: `string`
      - **Description**: The start IP address of the IP pool.
    - `last_address`:
      - **Type**: `string`
      - **Description**: The last IP address of the IP pool.
#### `update_policy`
**Type**: `string`
<br>
**Description**:<br>
The update policy of the cluster.
<br>
#### `maintenance_policy`
**Type**: `object`
<br>
**Description**:<br>
The maintenance policy of the cluster.
**Attributes**:
- `start_time`:
  - **Type**: `string`
  - **Description**: The time of the day when the maintenance starts, **%h:%m:%s**.
- `day_of_the_week`:
  - **Type**: `string`
  - **Description**: The day of the week when the maintenance starts, it is indicated by the first three letter of the day.
#### `kubernetes_version`
**Type**: `string`
<br>
**Description**:<br>
The version of kubernetes of the cluster.
<br>
#### `created_at`
**Type**: `string`
<br>
**Description**:<br>
The date and time when the cluster was created.
<br>
#### `kubeconfig`
**Type**: `string`
<br>
**Description**:<br>
The kubeconfig of the cluster. [kubeconfig](https://kubernetes.io/docs/reference/config-api/kubeconfig.v1/)
<br>
### Async Response 
```json
{
  "service_id": "ffffffff-ffff-ffff-ffff-ffffffffffff",
  "poolingURL": "https://<meson_ip>:7770/api/v1.0/running/<kaas_id>"
}
```
### Body Attributes
#### `service_id`
**Type**: `string`
<br>
**Description**:<br>
The unique identifier of the cluster on the cloud provider.
<br>

#### `poolingURL`
**Type**: `string`
<br>
**Description**:<br>
The URL to check the status of the request.