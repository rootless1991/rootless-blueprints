# Rootless Blueprint: Hardened Database Stack

This blueprint demonstrates how to move from a default Docker Compose configuration to a production-ready, hardened state.

## Security Improvements
| Flaw | Fix |
| :--- | :--- |
| Public Port Mapping | Isolated Bridge Networks |
| Root Execution | Non-privileged UID 70 |
| Broad Capabilities | cap_drop: ALL |
| Plaintext Secrets | Docker Secrets & Files |
| Writable File System | read_only: true |

## Quickstart
1. `git clone https://github.com/rootless1991/rootless-blueprints`
2. Run `docker compose -f after/compose.yaml up -d`
3. Verify with `docker compose ps`

## Verification
`docker inspect $(docker compose ps -q db)`
