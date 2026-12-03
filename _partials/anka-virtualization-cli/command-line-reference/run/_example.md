#### Shell Configuration Files / Environment

`anka run` executes the guest command directly. That command does not read shell startup files.

Anka Addons run inside the VM and provide `anka run`. Their `ankarun` program reads the VM user's login shell when `ankarun` starts, and it imports that environment into later `anka run` commands. On Apple Silicon the user shell is `/bin/zsh`, so `ankarun` imports `~/.zshenv`, `~/.zprofile`, and `~/.zlogin`. It does not import `~/.zshrc`. Edits to these files apply after the next VM start, when `ankarun` starts again. When the user shell is bash, `ankarun` imports the bash login files instead: `/etc/profile`, then the first file that exists among `~/.bash_profile`, `~/.bash_login`, and `~/.profile`.

`SHELL` in the imported environment is that user shell. On Apple Silicon, `printenv SHELL` prints `/bin/zsh`.

This example writes four files while the VM is already running. `ankarun` has already started, so `anka run env` does not show the new variables yet. `bash -lc` and `zsh -lc` read their own login files for that one command.

```shell
❯ anka run "${VM_NAME}" bash -c "echo 'export TEST_ZSHRC=yes' >> ~/.zshrc"
anka run "${VM_NAME}" bash -c "echo 'export TEST_ZPROFILE=yes' >> ~/.zprofile"
anka run "${VM_NAME}" bash -c "echo 'export TEST_PROFILE=yes' >> ~/.profile"
anka run "${VM_NAME}" bash -c "echo 'export TEST_BASH_PROFILE=yes' >> ~/.bash_profile"

❯ anka run "${VM_NAME}" /usr/bin/printenv SHELL
/bin/zsh

❯ anka run "${VM_NAME}" env | grep TEST_

❯ anka run "${VM_NAME}" bash -c "env | grep TEST_"

❯ anka run "${VM_NAME}" bash -ic "env | grep TEST_"

❯ anka run "${VM_NAME}" bash -lc "env | grep TEST_"
TEST_BASH_PROFILE=yes

❯ anka run "${VM_NAME}" zsh -c "env | grep TEST_"

❯ anka run "${VM_NAME}" zsh -ic "env | grep TEST_"
TEST_ZSHRC=yes

❯ anka run "${VM_NAME}" zsh -lc "env | grep TEST_"
TEST_ZPROFILE=yes

❯ anka stop "${VM_NAME}"

❯ anka run "${VM_NAME}" env | grep TEST_
TEST_ZPROFILE=yes

❯ anka run "${VM_NAME}" bash -c "env | grep TEST_"
TEST_ZPROFILE=yes

❯ anka run "${VM_NAME}" bash -ic "env | grep TEST_"
TEST_ZPROFILE=yes

❯ anka run "${VM_NAME}" bash -lc "env | grep TEST_"
TEST_ZPROFILE=yes
TEST_BASH_PROFILE=yes

❯ anka run "${VM_NAME}" zsh -c "env | grep TEST_"
TEST_ZPROFILE=yes

❯ anka run "${VM_NAME}" zsh -ic "env | grep TEST_"
TEST_ZPROFILE=yes
TEST_ZSHRC=yes

❯ anka run "${VM_NAME}" zsh -lc "env | grep TEST_"
TEST_ZPROFILE=yes
```

`~/.profile` is absent from every result above. Bash reads `~/.bash_profile` and does not continue to `~/.profile` when `~/.bash_profile` exists. Zsh does not read `~/.profile`.

`zsh -c` reads `~/.zshenv` immediately, including before the next VM start. This example does not write `~/.zshenv`, so `zsh -c` prints no `TEST_` variables. After the next VM start, variables exported from `~/.zshenv` and `~/.zlogin` are present in every command, together with `~/.zprofile`.

| Invocation | Startup files that command reads |
| --- | --- |
| `anka run <command>` | None. The process receives the environment `ankarun` imported at its start. |
| `bash -c` | None. |
| `bash -ic` | `~/.bashrc` |
| `bash -lc` | The first existing file of `~/.bash_profile`, `~/.bash_login`, and `~/.profile`. |
| `zsh -c` | `~/.zshenv` |
| `zsh -ic` | `~/.zshenv` and `~/.zshrc` |
| `zsh -lc` | `~/.zshenv`, `~/.zprofile`, and `~/.zlogin`. Not `~/.zshrc`. |

{{< hint info >}}
To pass host environment variables into the guest:

- `anka run -E` adds host variables that are not already set in the VM. A variable that already exists in the VM stays unchanged. Host variables whose names start with `ANKA_` are not passed.
- `anka run -e NAME=VALUE` sets `NAME` and replaces an existing VM variable with the same name. `anka run -e NAME` uses the host value of `NAME`.
- `anka run --env-file environment.txt` reads `NAME=VALUE` lines and replaces an existing VM variable with the same name. Put one variable on each line. A line that starts with `;` is a comment.

Do not combine `-E` with `-e` or `--env-file`.
{{< /hint >}}
