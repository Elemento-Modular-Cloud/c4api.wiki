# <span style="border-radius: 0.25rem; background-color: #F28E00; color: #fff; padding: 0.25rem 0.5rem;">GET</span> `/api/v1.0/status`
Returns details in plain text format about the Meson.

## Request
*No request content*

## Response
A text file containing the provider, supported services and OSes, with supported machine configuration ranges.

### Headers
| Header       | Value      |
|--------------|------------|
| content-type | text/plain |

### Body
```text
Provider: {PROVIDER}
Supported services:
- service1
- service2
- ...
- serviceN
Supported OSes:
- Debian
    - 11
    - 12
    - 13
- Ubuntu
    - Server 22.04
    - Desktop 22.04
    - Server 24.04
    - Desktop 24.04
- Windows
    - Server 2012
    - Server 2016
    - Server 2022
    - 10
    - 11
VM configuration ranges:
- CPU
    Cores 1;2;4;8;16;32;
- Memory
    Sizes 1GiB;2GiB;4GiB;8GiB
```
