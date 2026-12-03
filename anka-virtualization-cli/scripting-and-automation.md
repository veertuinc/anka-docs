---
title: "Scripting and Automation"
linkTitle: "Scripting and Automation"
weight: 3
description: >
  Observable Anka CLI behavior, exit codes, streams, file durability, and shutdown patterns for CI and automation scripts.
---

Use this page when you write CI pipelines or host scripts around the Anka CLI. It covers JSON output, command execution, stream behavior, file transfers, VM shutdown, and checks your script needs to run on the host.

For the full list of commands, options, and environment variables, see the [Command-line Reference]({{< relref "anka-virtualization-cli/command-line-reference.md" >}}) and [Modifying the Global Configuration]({{< relref "anka-virtualization-cli/modifying-the-global-configuration.md" >}}).

{{< include file="_partials/sudo-non-sudo-anka-cli.md" >}}

## Machine-readable output (`-j`)

Pass `-j` / `--machine-readable` (or set `ANKA_MACHINE_READABLE=1`) to get JSON on `stdout` instead of formatted tables:

```json
{
  "status": "OK",
  "code": 0,
  "body": {}
}
```

When a command fails with `-j`, `status` is `"ERROR"`, `code` is the numeric status code, and `message` holds the error text:

```json
{
  "status": "ERROR",
  "code": 2,
  "body": {},
  "message": "my-vm: not found"
}
```

{{< hint info >}}
`anka run` passes guest `stdout` and `stderr` directly through to the host, so `-j` does not wrap guest output in JSON. Parse guest output directly or write structured results to a file.
{{< /hint >}}

### Querying VM lists and properties

{{< include file="_partials/anka-virtualization-cli/command-line-reference/list/_example.md" >}}

{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/_example.md" >}}

## Running commands and handling streams (`anka run`)

{{< include file="_partials/anka-virtualization-cli/command-line-reference/run/_index.md" >}}

{{< include file="_partials/anka-virtualization-cli/command-line-reference/run/_extra.md" >}}

### Capturing `stdout` and `stderr` separately

Because `anka run` keeps `stdout` and `stderr` separate, redirect each stream to its own host file or pipe:

```shell
anka run my-vm bash -lc "your-build-command" \
  > /tmp/build.stdout.log \
  2> /tmp/build.stderr.log
RUN_EXIT=$?
```

If a host pipe reader needs to know when output finishes before the guest command exits, print a sentinel line from the guest command instead of waiting for an early EOF.

{{< include file="_partials/anka-virtualization-cli/command-line-reference/run/_example.md" >}}

## Transferring files and verifying durability (`anka cp`)

{{< include file="_partials/anka-virtualization-cli/command-line-reference/cp/_index.md" >}}

{{< include file="_partials/anka-virtualization-cli/command-line-reference/cp/_extra.md" >}}

### Verifying file integrity across host and guest

```shell
# Host -> Guest with checksum verification
EXPECTED_SHA=$(shasum -a 256 /path/on/host/input.tar.gz | awk '{print $1}')
anka cp /path/on/host/input.tar.gz my-vm:/tmp/input.tar.gz
anka run my-vm bash -lc "
  sync
  ACTUAL_SHA=\$(shasum -a 256 /tmp/input.tar.gz | awk '{print \$1}')
  test \"\${ACTUAL_SHA}\" = \"${EXPECTED_SHA}\"
"

# Guest -> Host with guest sync before copy
anka run my-vm bash -lc "your-command > /tmp/result.json && sync"
anka cp my-vm:/tmp/result.json /tmp/result.json
```

{{< include file="_partials/anka-virtualization-cli/command-line-reference/cp/_example.md" >}}

## Sharing host directories (`anka mount`)

On Apple Silicon, you can mount host directories into a running VM instead of copying files with `anka cp`. Check the sync rules below before sharing mutable files between host and guest scripts.

{{< include file="_partials/anka-virtualization-cli/command-line-reference/mount/_extra.md" >}}

For full usage and examples, see [Sharing Host Directories]({{< relref "anka-virtualization-cli/getting-started/creating-vms/sharing-host-directories.md" >}}).

## Stopping VMs (`anka stop` and `anka show`)

{{< include file="_partials/anka-virtualization-cli/command-line-reference/stop/_index.md" >}}

{{< include file="_partials/anka-virtualization-cli/command-line-reference/stop/_extra.md" >}}

{{< include file="_partials/anka-virtualization-cli/command-line-reference/stop/_example.md" >}}

{{< include file="_partials/anka-virtualization-cli/command-line-reference/show/_extra.md" >}}

## CLI guarantees vs. external host checks

The table below shows what the Anka CLI handles and what your script needs to check on its own:

| Requirement | Covered by Anka CLI | What to check in your script |
| --- | --- | --- |
| Guest command exit status | Yes (`anka run` returns guest exit code, or `125`/`126`/`127` on CLI/exec errors) | Check `$?` after `anka run`. |
| Separate `stdout` and `stderr` capture | Yes (streams stay separate over POSIX descriptors) | Redirect `>` and `2>` independently. |
| Detecting host `stdout`/`stderr` write errors during `anka run` | No (`anka run` drops remaining bytes on host write failure and still returns the guest exit code) | Verify expected output files or markers on the host after `anka run` exits. |
| Independent per-stream EOF before process exit | No (both streams close when `anka run` exits) | Print a sentinel line if a pipe reader needs mid-run boundaries. |
| Crash-durable host output files | Not guaranteed by CLI | Flush host output files (`fsync` or `sync`) after `anka run` or `anka cp` if they must survive a host crash. |
| Detecting mid-transfer host-to-guest `anka cp` truncation | No (path/open errors exit `1`, but filling the guest volume mid-write can exit `0` with a truncated file) | Verify file size or `shasum` inside the VM via `anka run`. |
| Confirming graceful stop vs. forced fallback | Partial (`anka stop` waits up to `operations_timeout`, then falls back and exits `0`; multi-VM timeout stops can leave earlier VMs running) | Stop one VM per `anka stop <vm>` call and check `status == "stopped"` with `anka -j show <vm>`. |
| Confirming host VM file handles are closed before accessing VM storage directly | Confirm `status == "stopped"` via `anka -j show <vm>` | If accessing host VM storage directly, check with `lsof` against the VM directory under `vm_lib_dir` / `img_lib_dir`. |

### Relevant global configuration options

Check or set these values with `anka config`, or override them for one command with `ANKA_<UPPERCASE_NAME>`:

| Setting | Default | Purpose in automation |
| --- | --- | --- |
| `operations_timeout` | `300` | Maximum seconds `anka stop` waits for graceful guest shutdown before falling back to a forced stop. |
| `ANKA_MACHINE_READABLE` | `0` | Set to `1` to enable JSON output globally (same as `-j`). |

## End-to-end automation example

This script runs a build inside a VM, splits `stdout` and `stderr` into separate logs, copies out a result file, and stops the VM:

```bash
#!/usr/bin/env bash
set -euo pipefail

VM_NAME="my-build-vm"
STDOUT_LOG="/tmp/${VM_NAME}.stdout.log"
STDERR_LOG="/tmp/${VM_NAME}.stderr.log"
ARTIFACT_HOST="/tmp/build-result.json"

cleanup() {
  anka stop "${VM_NAME}" >/dev/null 2>&1 || true
}
trap cleanup EXIT

# 1. Start the VM
anka start "${VM_NAME}"

# 2. Run the workload, separating stdout/stderr and syncing guest files
set +e
anka run "${VM_NAME}" bash -lc '
  set -euo pipefail
  echo "Starting build..."
  echo "{\"ok\": true}" > /tmp/build-result.json
  sync
' > "${STDOUT_LOG}" 2> "${STDERR_LOG}"
RUN_STATUS=$?
set -e

if [[ "${RUN_STATUS}" -ne 0 ]]; then
  echo "Guest command failed with status ${RUN_STATUS}" >&2
  cat "${STDERR_LOG}" >&2
  exit "${RUN_STATUS}"
fi

# 3. Copy the artifact back to the host and verify it is non-empty
anka cp "${VM_NAME}:/tmp/build-result.json" "${ARTIFACT_HOST}"
test -s "${ARTIFACT_HOST}"

# 4. Stop the VM gracefully and confirm status
anka stop "${VM_NAME}"
VM_STATUS=$(anka -j show "${VM_NAME}" | jq -r '.body.status')
if [[ "${VM_STATUS}" != "stopped" ]]; then
  echo "Expected VM status 'stopped', got '${VM_STATUS}'" >&2
  exit 1
fi
```
