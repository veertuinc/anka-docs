Pull more than one thin tag onto the same VM.

{{< hint warning >}}
Anka applies a thin tag once. The layer stays in a local tag on the host. A later pull of the same layer digest prints `already up-to-date` and leaves the VM unchanged. A pull of the full base tag does not delete that local tag. See [A thin tag is applied once]({{< relref "templates-and-registries/using-an-oci-registry/oci-tags.md#a-thin-tag-is-applied-once" >}}).
{{< /hint >}}

{{< hint info >}}
Later pulls can come from other OCI registries.
{{< /hint >}}

Let's use Homebrew as an example. Homebrew publishes bottles as OCI archives. This means we can pull `cmake` onto an Anka VM **without installing Homebrew, adding a symlink, or changing `PATH`**.

By default, a bottle stores its files under a version directory such as `cmake/4.3.4`. Anka's `--transform` option rewrites that prefix to `usr/local`, so `cmake` is exactly where you want it for the default PATH to see it.

```bash
❯ anka pull 27.0.1 oci://ghcr.io/homebrew/core/cmake:4.3.4 --transform 's|cmake/4.3.4|usr/local' --dry-run
usr/local/
usr/local/.brew/
usr/local/.brew/cmake.rb
usr/local/LICENSE.rst
usr/local/README.rst
usr/local/bin/
usr/local/bin/ccmake
usr/local/bin/cmake
usr/local/bin/cpack
usr/local/bin/ctest
. . .
anka pull 27.0.1 oci://ghcr.io/homebrew/core/cmake:4.3.4 --transform 's|cmake/4.3.4|usr/local'
100% [||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||]          
9eec878a-7f16-492f-97e9-88e7247e43a5: pulled 19.20MiB for tag cmake--4.3.4
```

You'll see the files in the VM's `/usr/local` directory.

{{< imgwithlink src="images/whats-new/anka-3.10.0/cmake-in-vm.png" width="500" >}}

You'll also see the tag locally under `anka list` and `anka show` commands.

```bash
❯ anka show 27.0.1 tag
+--------------+--------------------+----------------------+---------+----------+
| tag          | name               | creation_date        | state   | size     |
+--------------+--------------------+----------------------+---------+----------+
| vanilla      | 27.0.1             | Oct 12 11:48:18 2026 | stopped | 29.45GiB |
+--------------+--------------------+----------------------+---------+----------+
| cmake--4.3.4 | 27.0.1             | Oct 2 15:19:08 2026  | stopped | 256MiB   |
+--------------+--------------------+----------------------+---------+----------+
```

If I wanted, I could put a default in /usr/local, then install a different version of cmake into /usr/local, but with the versions folder.

```bash
❯ anka pull 27.0.1 oci://ghcr.io/homebrew/core/cmake:4.4.4 --transform 's|cmake|usr/local/cmake' --dry-run
usr/local/cmake/4.4.4
usr/local/cmake/4.4.4/.brew/
usr/local/cmake/4.4.4/.brew/cmake.rb
usr/local/cmake/4.4.4/LICENSE.rst
usr/local/cmake/4.4.4/README.rst
usr/local/cmake/4.4.4/bin/
usr/local/cmake/4.4.4/bin/ccmake
usr/local/cmake/4.4.4/bin/cmake
usr/local/cmake/4.4.4/bin/cpack
usr/local/cmake/4.4.4/bin/ctest
❯ anka pull 27.0.1 oci://ghcr.io/homebrew/core/cmake:4.4.4 --transform 's|cmake|usr/local/cmake'
100% [||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||]          
9eec878a-7f16-492f-97e9-88e7247e43a5: pulled 19.24MiB for tag cmake--4.4.4
❯ anka show 27.0.1 tag
+--------------+--------------------+----------------------+---------+--------+
| tag          | name               | creation_date        | state   | size   |
+--------------+--------------------+----------------------+---------+--------+
| cmake--4.3.4 | 27.0.1             | Jun 19 00:32:17 2026 | stopped | 256MiB |
+--------------+--------------------+----------------------+---------+--------+
| cmake--4.4.4 | 27.0.1             | Oct 2 15:19:08 2026  | stopped | 231MiB |
+--------------+--------------------+----------------------+---------+--------+
```

{{< hint warning >}}
`anka delete 27.0.1 --tag cmake--4.4.4` removes the local tag. The files from that tag stay on the current VM. To return the current VM to the state before the thin pull, pull a full tag again. The full tag can come from the Anka Registry or from an OCI registry. That full pull leaves the other local thin tags on the host.
{{< /hint >}}

### A thin tag is applied once

A thin pull stores the layer in a local tag on the host. Anka copies the files onto the VM on that first pull. It does that once for each layer digest.

The local tag name is the repository name, two hyphens, and the remote tag. `oci://ghcr.io/homebrew/core/cmake:4.3.4` creates the local tag `cmake--4.3.4`. `anka show <vm> tag` lists these tags.

A later `anka pull --thin` of the same digest finds the layer in that local tag. The command succeeds and prints `already up-to-date`. The VM stays as it is. With `ANKA_LOG_LEVEL=debug`, the log contains `layer <digest> found locally`.

A pull of the full base tag checks out the base tag. The files from the thin tag are not on the current VM. The local thin tag stays. The next thin pull of the same digest finds that layer and does not copy the files onto the VM.

Each local thin tag keeps its own disk chain. The full pull moves the current VM back to the base chain and leaves the thin tag's chain on the host. The next thin pull uses that old chain. When the layer digest is already in the chain, the pull stops.

A new full tag, another pull of the base, or another change to the base disk has the same result. Anka does not copy the old thin layers onto that base. The local thin tags stay until you remove them.

This is the sequence that looks like a no-op:

1. Pull the base template. The VM matches that full tag.
2. On a clone, change files and push the clone with `--thin`.
3. `anka pull --thin` of that tag onto the base VM. Anka applies the files once and creates the local tag.
4. Pull the base template again. The file changes from step 2 are gone. The local thin tag is still on the host.
5. `anka pull --thin` of the same tag and digest. Anka prints `already up-to-date`. The file changes from step 2 are still absent.

Apply the thin tags again in this order:

1. Pull the full base tag, so the current disk is that base.
2. Remove the local thin tags.
3. Pull each thin tag again, in the original order.

Pull the base tag with `--shrink` when every other local tag is a thin tag you will pull again. `--shrink` deletes every local tag except the tag you pull:

```bash
❯ anka pull --shrink 27.0.1 -t vanilla
❯ anka pull --thin 27.0.1 oci://registry.example.com/v2/xcode:27.1
❯ anka pull --thin 27.0.1 oci://ghcr.io/homebrew/core/cmake:4.4.4 --transform 's|cmake/4.4.4|usr/local'
```

To remove one thin tag and keep the other local tags, pull the full base tag, then delete that thin tag:

```bash
❯ anka pull 27.0.1 -t vanilla
❯ anka show 27.0.1 tag
❯ anka delete 27.0.1 --tag xcode--27.1 --yes
❯ anka pull --thin 27.0.1 oci://registry.example.com/v2/xcode:27.1
```

Delete the local thin tag after the current VM is the full base tag. `anka delete --tag` removes the tag name. The layer stays on the current disk when that disk still has the layer. The next thin pull then finds the layer and prints `already up-to-date`.

When a thin pull applies a new layer, `--shrink` then deletes the other local tags, including the base tag, and keeps the thin tag. Put `--shrink` on the pull of the full base tag.

A new layer digest is a different layer. When the local thin tag still exists, Anka adds the new layer onto that tag's disk chain. The current VM disk is a separate chain until you delete the local tag and pull again.

### Pull a GGUF model from Hugging Face

Starting in version 3.10, Anka can pull GGUF models that [Hugging Face](https://huggingface.co) and [Ollama](https://ollama.ai) publish as OCI artifacts. The flow is the same as a Homebrew bottle: give `anka pull` the VM name and the `oci://` URL. Anka applies standard tar layers and layers with media type `application/vnd.ollama.image`.

```bash
❯ anka pull 27.0.1 oci://hf.co/MaziyarPanahi/Llama-3.2-1B-Instruct-GGUF:Q4_K_M
```

The text after the colon is the quantization, such as `Q4_K_M`. Anka stores the model under the guest user's Hugging Face Hub cache (by default `~/.cache/huggingface/hub`). A later job can load the weights from that cache. The job does not need a large download from the internet at run time.

Set `ANKA_MODEL_CACHE` to a path relative to the guest home directory when you need a different cache root.
