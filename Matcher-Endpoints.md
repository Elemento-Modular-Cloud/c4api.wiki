# Meson (Compute) Endpoints

## Table of Contents
- [[GET /status|matcher-get-status]]
- [[GET /statusjson|matcher-get-statusjson]]
- [[GET /running|matcher-get-running]]
- [[GET /canallocate|matcher-get-canallocate]]
- [[POST /register|matcher-post-register]]
- [[DELETE /unregister|matcher-delete-unregister]]

## Matcher structure
A Meson Matcher creates a `virtual machine` (VM) for a given client.
The machine is created on the **cloud provider** associated with the Meson.

The matcher server listens on port `7777`:
    
    http://localhost:7777/api/v1/health