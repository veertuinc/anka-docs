Starting in 3.9.0, we've added support for sharing host directories as inside of the VM.

{{< hint info >}}
This is not currently supported on Intel.
{{< /hint >}}

### High level

- Supports multiple VMs mounting the same folder from host
- Supports `anka mount` + `anka unmount`
- Supports `anka modify {vm} mount` + `anka modify delete mount` so that you automatically mount the same location no matter what host is running the VM Template.
- Survives VM reboots
- You can mount a host application, such as Xcode, and run it in the VM

### Command line reference

{{< include file="_partials/anka-virtualization-cli/command-line-reference/mount/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/unmount/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/mount/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/modify/delete/mount/_index.md" >}}
{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/mount/_index.md" >}}

### Examples

{{< hint info >}}
The folders you mount are all available under `/Volumes/My Shared Files` in the VM. This is not something we can change and is enforced by Apple.
{{< /hint >}}

```bash
❯ anka run test bash -c "ls -alht /Volumes/"
total 0
drwxr-xr-x   4 root  wheel   128B May  4 08:59 .
lrwxr-xr-x   1 root  wheel     1B May  4 08:59 Macintosh HD -> /
drwxr-xr-x  22 root  wheel   704B Apr  6 01:10 ..
drwxr-xr-x   1 anka  staff     0B Dec 31  1969 My Shared Files

❯ anka run test bash -c "ls -alht /Volumes/My\ Shared\ Files/"
total 0
drwxr-xr-x  4 root  wheel   128B May  4 08:59 ..
drwxr-xr-x  1 anka  staff     0B Dec 31  1969 .

❯ anka mount test ~/
/Volumes/My Shared Files/nathanpierce

❯ anka run test bash -c "ls -alht /Volumes/My\ Shared\ Files/"
total 16
drwxr-xr-x@ 245 anka  staff   7.7K May  4  2026 nathanpierce
drwxr-xr-x    4 root  wheel   128B May  4 08:59 ..
drwxr-xr-x    1 anka  staff     0B Dec 31  1969 .

❯ echo "hello" > ~/testfile1

❯ cat ~/testfile1
hello

❯ anka run test bash -c "cat /Volumes/My\ Shared\ Files/nathanpierce/testfile1"
hello
```

You can see what folders are mounted with:

```bash
❯ anka mount test
+------+---------------------+-------------------+---------------------------------------+
| fsid | host_path           | guest_folder_name | guest_path                            |
+------+---------------------+-------------------+---------------------------------------+
| 1    | /Users/nathanpierce | nathanpierce      | /Volumes/My Shared Files/nathanpierce |
+------+---------------------+-------------------+---------------------------------------+

❯ anka show test mount
+---------------------+---------------------------------------+
| host_path           | guest_path                            |
+---------------------+---------------------------------------+
| /Users/nathanpierce | /Volumes/My Shared Files/nathanpierce |
+---------------------+---------------------------------------+
```

### Mount and run host applications

Mount an application from the host and run it in the VM. Keep several Xcode versions on the host and mount the version you want to use. The installs stay on the host, so the VM template and tag stay smaller. Several VMs can mount the same application.

```bash
❯ anka mount test /Applications/Xcode_16.4.app
/Volumes/My Shared Files/Xcode_16.4.app

❯ anka run test "/Volumes/My Shared Files/Xcode_16.4.app/Contents/Developer/usr/bin/xcodebuild" -version
```

Point `xcode-select` at the mounted application when other tools call `xcodebuild` from `PATH`:

```bash
❯ anka run test sudo xcode-select -s "/Volumes/My Shared Files/Xcode_16.4.app/Contents/Developer"
```

Save the mount on the template so Anka attaches it each time the VM starts. The host path must exist on the machine that starts the VM.

```bash
❯ anka modify test mount /Applications/Xcode_16.4.app
```

The folder name in the VM is the last part of the host path. Mount each Xcode `.app` on its own so each version has its own folder under `/Volumes/My Shared Files`. If two mounts would use the same name, set a guest folder name:

```bash
❯ anka mount test /Applications/Xcode.app:Xcode_16.4.app
/Volumes/My Shared Files/Xcode_16.4.app
```

You can mount the host `/Applications` directory in one step:

```bash
❯ anka mount test /Applications
/Volumes/My Shared Files/Applications
```

If a script looks for the application under `/Applications` in the VM, add a symlink:

```bash
❯ anka run test sudo ln -sfn "/Volumes/My Shared Files/Xcode_16.4.app" /Applications/Xcode_16.4.app
```

In a VM with a graphical session, launch the application with `open`:

```bash
❯ anka run test open "/Volumes/My Shared Files/Xcode_16.4.app"
```

Host to guest updates follow the sync rules at the top of this page.

You can disable the automounting of the volume that holds the folders in the VM globally in the host by changing `anka config mount_prestart_automount_device` to `0`:

```bash
❯ anka config | grep automount
| mount_prestart_automount_device | 1 
```