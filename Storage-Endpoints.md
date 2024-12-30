# Storage Endpoints

## Table of Contents
- [[POST /create|storage-post-create]]
- [[POST /info|storage-post-info]]
- [[POST /accessible|storage-post-accessible]]
- [[POST /destroy|storage-post-destroy]]
- [[GET /cancreate|storage-get-cancreate]]

## Storage structure
A Meson Storage creates a `disk` (volume) for a given client.
The disk is created on the **cloud provider** associated with the Meson.
The storage server listens on port `7772`:

    http://localhost:7772/api/v1/health