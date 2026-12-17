```shell
> anka mount --help
usage: mount [options] vmid [host_path[:guest_folder_name[:ro|:rw]]]

   Mounts a host path to a running VM

arguments:
  vmid                     VM name or UUID
  host_path[:guest_folder_name[:ro|:rw]]
                           Mount host_path, an optional guest_folder_name (which defaults to host_path folder name if not provided), and an optional access mode (ro or rw)

options:
  --ro                     Mount the host directory as read-only for the VM
```
