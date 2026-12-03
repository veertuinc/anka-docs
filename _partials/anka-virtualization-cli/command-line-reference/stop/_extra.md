---
---

### Stop behavior and timeouts

`anka stop <vm>` requests an orderly macOS shutdown inside the guest and waits in the foreground until the VM exits. `anka stop --force <vm>` stops the VM right away without waiting for macOS to shut down, so in-flight guest disk writes are not flushed. Use `--force` only when a VM does not respond.

Graceful shutdown waits up to `operations_timeout` seconds (default `300`, set via `anka config operations_timeout` or `ANKA_OPERATIONS_TIMEOUT`). If the guest does not power off before the timeout, or if guest addons are not connected, `anka stop` falls back to a forced stop.

A few behaviors matter in scripts:

- Interrupting `anka stop` (`SIGINT` or `SIGTERM`) stops the CLI from waiting, but it does not cancel a shutdown request that was already sent to the guest.
- `anka stop` returns exit code `0` even after a timeout fallback or when guest addons are not connected. Check `anka -j show <vm>` after `anka stop` returns if your script needs to confirm the VM stopped.
- If a graceful `anka stop <vm1> <vm2>` hits `operations_timeout`, earlier VMs in the list can stay `running` while the command still exits `0`. Stop one VM per `anka stop <vm>` call and check each VM's status afterward.
