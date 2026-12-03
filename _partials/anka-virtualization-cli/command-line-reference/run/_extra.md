---
---

{{< hint info >}}
`anka run` executes the guest command directly and does not read shell startup files for that command. `ankarun`, from Anka Addons inside the VM, imports the VM user's login-shell environment when `ankarun` starts. To read startup files for one command, run `bash -lc`, `bash -ic`, `zsh -lc`, or `zsh -ic`.
{{< /hint >}}

### Run exit codes, signals, and streams

When the guest command finishes, `anka run` returns its exit code. For CLI and launch errors, `anka run` returns:

- `125` if Anka cannot start or connect to the VM
- `126` if the guest command cannot be executed due to permissions
- `127` if the guest command is not found or waiting for the process fails

While a foreground command runs, `anka run` forwards `SIGHUP`, `SIGINT`, `SIGQUIT`, `SIGTERM`, `SIGINFO`, `SIGUSR1`, and `SIGUSR2` to the guest process. To launch a command without blocking, pass `-b` / `--background` to print the guest PID immediately, then wait on one or more PIDs later with `anka run <vm> wait [pid...]`.

`anka run` runs without a TTY over standard POSIX `stdin`, `stdout`, and `stderr`. `stdout` and `stderr` stay separate, so you can redirect them to different files or pipes on the host. Closing host `stdin` sends EOF to the guest process's `stdin`. Host `stdout` and `stderr` both close when the guest command exits, not separately mid-command; if the guest closes `stdout` early while keeping `stderr` open, host readers will not see `stdout` EOF until the command exits. If writing `stdout` or `stderr` on the host fails (for example, when a host pipe closes early), `anka run` drops the remaining output and still returns the guest command's exit code.

If a guest command writes files inside the VM that you plan to read back or keep across a shutdown, run `sync` inside the guest before exiting the command or stopping the VM. If a host-redirected output file must survive a host crash right after `anka run` exits, flush it on the host with `fsync` or `sync`.
