---
date: 2026-12-16T01:00:00-00:00
title: "Anka Virtualization 3.10.3"
---

## Read-only host directory mounts

A host directory mount can be read-only. The guest can read the files. The guest cannot create, change, or delete them. The files on the host stay as they are.

Use this when you mount an app from the host, such as Xcode. The VM can open the app. The VM cannot change that app on the host.

```bash
❯ anka mount --ro vmName /Applications/Xcode.app
```

Read-write is still the default. Each mount has its own mode, so one VM can have a read-only directory and a writable directory at the same time.

The guest sees the directory under `/Volumes/My Shared Files/<guest_folder_name>`.

Mount a directory on a running VM with `--ro`, or with the `:ro` suffix:

```bash
❯ anka mount --ro vmName /host/src:sources
❯ anka mount vmName /host/src:sources:ro
```

Save the mode in the VM configuration. Use `--rw` to make that mount writable again:

```bash
❯ anka modify vmName mount --ro /host/src:sources
❯ anka modify vmName mount --rw /host/src:sources
```

Share the directory when the VM starts:

```bash
❯ anka start vmName --mount-ro /host/src:sources
❯ anka start vmName --mount /host/src:sources:ro
```

`--mount-ro` replaces a saved read-write mount when the guest folder name is the same.

A read-only mount from `anka mount` stays read-only after the guest reboots.

The CLI rejects these combinations:

- `--ro` and `--rw` on the same command
- `--ro` together with a `:rw` suffix
- an access mode other than `ro` or `rw`
- `anka start --mount-ro` together with a `:rw` suffix

`anka show`, `anka show <vm> mount`, and `anka mount <vm>` report `read_only` for each mount.
