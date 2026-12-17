```shell
> anka start --help
usage: start [options] vmid

   Start or resume a VM

arguments:
  vmid                     VM to start

options:
  -f,--force               Start VM with minimum checks
  --login-passwd <val>     Provide the user password (not needed if auto-login enabled - default)
  -q,--quiet               Minimize output
  -v,--view                Open VM in an Anka window
  -u,--update-addons       Start in (auto)update mode
  --mount <val>            Share host_path[:guest_folder_name[:ro|:rw]] at boot (guest_folder_name defaults to host_path folder name)
  --mount-ro <val>         Share host_path[:guest_folder_name] as read-only at boot (guest_folder_name defaults to host_path folder name)
  --disable-auto-mount     Disable automatic in-guest mounting of shared folders
```
