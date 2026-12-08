# Short #2: One Runaway Container Can Crash Your Entire Server (3-Line Fix)

By default, a Docker container has **no memory cap, no CPU cap, and no PID limit**. A single memory leak or fork bomb can starve the host kernel and take down every service on the machine.

## Quick Verification

Start both stacks:

```bash
docker compose -f before/compose.yaml up -d --remove-orphans
docker compose -f after/compose.yaml up -d --remove-orphans
```

### 1. Inspect the Unhardened Container (`before`)

```bash
docker inspect -f '{{.HostConfig.Memory}} {{.HostConfig.NanoCpus}} {{.HostConfig.PidsLimit}}' $(docker compose -f before/compose.yaml ps -q worker)
```

Expected output:

```text
0 0 <no value>
```

### 2. Inspect the Hardened Container (`after`)

```bash
docker inspect -f '{{.HostConfig.Memory}} {{.HostConfig.NanoCpus}} {{.HostConfig.PidsLimit}}' $(docker compose -f after/compose.yaml ps -q worker)
```

Expected output:

```text
268435456 500000000 100
```

- `268435456` bytes = `256 MiB` RAM cap (`mem_limit: 256m`)
- `500000000` nanocpus = `0.50` vCPU cap (`cpus: "0.50"`)
- `100` max PIDs (`pids_limit: 100`)

### 3. Teardown

```bash
docker compose -f before/compose.yaml down -v --remove-orphans
docker compose -f after/compose.yaml down -v --remove-orphans
```
