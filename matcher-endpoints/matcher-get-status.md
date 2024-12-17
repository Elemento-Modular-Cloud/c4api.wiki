# **GET** `/api/v1.0/status`
Returns a list of *all running machines*, no matter who the owner is.

## Request
*No request content*

## Response
A list of all running machines

### Headers
| Header       | Value      |
|--------------|------------|
| content-type | text/plain |

### Body
```text
{"data": "json-string array of all running VMs"}
```
