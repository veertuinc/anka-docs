---
---

### Copy behavior and durability

`anka cp <vm>:<src> <host_dst>` reads the file from the guest and writes it to the host before returning. Flush the destination file on the host if it must survive a host crash right after `anka cp` exits.

`anka cp <host_src> <vm>:<dst>` returns exit code `1` if the guest parent directory is missing or the target volume is already full. If a write fails mid-transfer (for example, when the guest volume fills up during the copy), `anka cp` can exit `0` and leave a truncated file in the guest.

When a script copies files into a VM and needs to confirm the full file landed, check the file size or `shasum` inside the VM via `anka run`, and run `sync` in the guest if you stop the VM right afterward. On Apple Silicon, consider [sharing host directories]({{< relref "anka-virtualization-cli/getting-started/creating-vms/sharing-host-directories.md" >}}) with `anka mount` instead of copying files back and forth.
