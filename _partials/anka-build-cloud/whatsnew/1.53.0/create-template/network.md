**Mode** is `shared` (the default), `host`, `bridge`, or `disconnected`. **Bridge interface** and **VLAN ID** apply only when mode is `bridge`. VLAN ID is a whole number from 0 to 4094. See [Understanding VM networking]({{< relref "anka-virtualization-cli/getting-started/understanding-vm-networking.md" >}}).

**VM-host connections** is `local (allow)` or `no-local (prevent)`. These match `anka modify --local` and `anka modify --no-local`.
