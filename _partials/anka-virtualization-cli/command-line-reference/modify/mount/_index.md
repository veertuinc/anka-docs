```shell
> anka modify 26.6.2 mount --help
usage: mount [options] host_path[:guest_folder_name[:ro|:rw]]...

   Add a host path to the VM's mounts

arguments:
  host_path[:guest_folder_name[:ro|:rw]]
                           Add host_path, an optional guest_folder_name (which defaults to host_path folder name), and an optional access mode (ro or rw) to template config

options:
  --ro                     Mark the mount(s) as read-only for the VM
  --rw                     Mark the mount(s) as writable (default) for the VM
```
