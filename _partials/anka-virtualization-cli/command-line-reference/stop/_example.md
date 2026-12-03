---
---

### Stop examples

```shell
# Graceful shutdown (waits up to operations_timeout, default 300s)
❯ anka stop my-vm

# Graceful shutdown with a shorter timeout for one command
❯ ANKA_OPERATIONS_TIMEOUT=120 anka stop my-vm

# Forceful stop when a VM is unresponsive
❯ anka stop --force my-vm

# Stop all running VMs
❯ anka stop --all

# Machine-readable output
❯ anka -j stop my-vm
{"status":"OK","code":0,"body":{}}
```
