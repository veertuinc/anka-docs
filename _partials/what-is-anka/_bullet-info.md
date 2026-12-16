
* Easy to install and use; Docker-like experience.
* Built on Apple's native hypervisor and virtualization, utilizing macOS resource scheduling, power management, and consistency.
* Optimized and configurable VM networking.
* Optimized disk performance and optimizations to minimize host level usage.
* Access to Paravirtualized Graphics (GPU) inside of VMs.
* VM management through the Anka Virtualization CLI, UI app, or web based Build Cloud Controller UI and API.
* Store VM templates in the Anka Registry or in any OCI Distribution–compliant registry (Docker Hub, Amazon ECR, Google Artifact Registry, JFrog Artifactory, Zot). See [Templates and Registries]({{< relref "templates-and-registries/_index.md" >}}).
* Add tools to any VM as thin [OCI tags]({{< relref "templates-and-registries/using-an-oci-registry/oci-tags.md" >}}), including public OCI artifacts like Homebrew bottles. One thin tag works on VMs with different names and macOS versions.
* Describe a VM in an [Ankafile]({{< relref "anka-virtualization-cli/getting-started/creating-vms/creating-vms-with-an-ankafile.md" >}}): the macOS version and the thin tags to pull. `anka create` builds the VM from that file.
* Ability to suspend and then instantly start VMs from a specific state. On Apple Silicon, suspended VMs cannot move between hosts (Apple limitation).
* Attach physical USB devices (like an iPhone) to VMs for on-device testing (Intel only).
* Compatible with T2-equipped Intel Macs and Apple Silicon.
* Can be installed on almost all Apple-supported macOS host versions. See [MacOS Host Version Support]({{< relref "anka-virtualization-cli/getting-started/installing-the-anka-virtualization-package.md#macos-host-version-support" >}}).
* Install and run almost all modern Apple-supported macOS versions inside of VMs. See [Supported macOS versions]({{< relref "anka-virtualization-cli/getting-started/creating-vms/supported-macos-versions.md" >}}).

DevOps teams implementing Anka install and operate it on their own infrastructure -- whether on premises behind your firewall, on rented Macs, or on AWS EC2 Mac instances in your own AWS account. The Anka Virtualization package can be installed onto macOS hosts that match our [host support matrix]({{< relref "anka-virtualization-cli/getting-started/installing-the-anka-virtualization-package.md#macos-host-version-support" >}}). The Anka Build Cloud Controller & Registry can run as [standalone binaries on macOS]({{< relref "anka-build-cloud/getting-started/setup-controller-and-registry-mac.md" >}}), [a docker-compose package]({{< relref "anka-build-cloud/getting-started/setup-controller-and-registry.md" >}}), and also with our [Build Cloud Controller & Registry Helm Chart](https://github.com/veertuinc/helm-charts/tree/main/charts/anka-build-cloud) for Kubernetes users.

You can find several [CI/CD plugins or integrations]({{< relref "plugins-and-integrations/_index.md" >}}) we maintain for our users that abstract the lower level work of pulling and starting VMs for your jobs. Whether it's on-demand/ephemeral, long-running, and single-use macOS VMs for your developers, iOS, or native app building/testing/CI/CD, Anka will be a good fit for you.

Anka also enables a docker-like experience for teams to create and store project specific VM templates (a.k.a "images") and tags, including commands to interact with the VM like start, stop, clone, suspend, modify the VM configuration (like cpu or ram), and execution of VM level shell commands.

* Use the [Anka Virtualization CLI]({{< relref "anka-virtualization-cli/getting-started" >}}) and [Packer](https://github.com/veertuinc/packer-plugin-veertu-anka) to create Anka VM Templates for different versions of macOS, Xcode, etc.
* Store your VM Templates with a specific Tag in the Anka Build Cloud Registry so you can distribute or pull them to different machines and ensure the same starting VM state for every single CI/CD job that runs a VM. You can clone all VMs from a single base VM and they will re-use layers, optimizing disk space on both the Registry and Anka Nodes/hosts.
* Or store them in your own OCI registry, and keep each tool as a separate thin tag that you pull onto a base VM. You can also use both registries together. See [Templates and Registries]({{< relref "templates-and-registries/_index.md" >}}) to choose a path.

![Anka Registry pull and show VM]({{< siteurl >}}images/what-is-anka/registry-list-pull-show.png)
