# Paas Services

## Table of Contents
- [[S3|s3-docs]]
- [[Kubernetes KAAS|kaas-docs]]
- [[Load Balancer|loadbalancer-docs]]
- [[Elastic IP|elasticip-docs]]
- [[Database as a service|dbaas-docs]]

## Paas structure
The Platform as a Service (PaaS) services are provided by Meson to the clients.
The services are different for each cloud provider.

By default, (using the [csp template](https://github.com/elemento-Modular-Cloud/elemento-meson-csp/)) the paas name is given in the url of the request.
The services names are arbitrary decided by Elemento (e.g. `s3`, `kaas`, `loadbalancer`, `elasticip`).
**Example**:
```
http://localhost:7777/api/v1/s3/running
http://localhost:7777/api/v1/kaas/create
```

Meson side, the service is got from the url and checks if there is a service with `service_<name_of_the_service>`
in the directory.
e.g. for `s3` the main_services automatically search for service_s3 in the directory.
The Meson import dynamically the service class.
The class of the service (defined in the service file) must have the following methods:
- retrieve_global_configs
- retrieve_global_config
- is_config_available
- billing
- setup_config
- create
- create_async
- delete