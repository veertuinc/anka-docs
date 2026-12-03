---
---

### VM status values

`anka show` and `anka list` report one of three `status` values:

| Status | Meaning |
| --- | --- |
| `running` | The VM is started and accepting CLI requests. |
| `stopped` | The VM is stopped. |
| `suspended` | The VM has saved state (see [`anka suspend`]({{< relref "anka-virtualization-cli/getting-started/modifying-your-vm.md" >}})). |

{{< hint info >}}
If your automation accesses VM disk or state files directly on the host after a stop, confirm that `anka -j show <vm>` reports `status: "stopped"` and verify no host process holds open handles on the VM directory before reading or copying VM storage.
{{< /hint >}}
