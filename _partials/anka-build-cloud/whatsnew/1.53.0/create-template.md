### Create a template from the Controller {#create-template}

Starting in 1.53.0, **Templates > Create** builds a macOS VM on a node and pushes it to the Registry. The Controller runs `anka create` on that node, applies the settings from this form, pushes the template with the tag you set, and then deletes the local VM. The same job is available through the [Create Template API]({{< relref "anka-build-cloud/working-with-controller-and-API.md#create-template-api" >}}).

{{< imgwithlink src="images/whats-new/1.53.0/create-template.jpg" >}}

The screenshot shows the top of the page. Hardware, the guest account, networking, port forwarding, and IP filter rules continue below **Name**. **Recent creations** lists jobs from the last 24 hours.

When authorization is on, enable **Create** under **Create Template** for the permission group. When resource management is on, select an owner group you belong to. That group also needs **Create Instance** on the node. After a successful push, the owner group can list the template, pull it, push a tag, delete or revert it, and read its config. If the push succeeds and that grant fails, the job stays done and shows the access error.

#### Node

Select a node, a node group, or both.

- The node must be online. Offline nodes stay in the list and cannot be selected. A node in Drain Mode can be selected.
- **Node group** is shown when node groups are enabled and resource management is off. If you select only a group, the Controller picks the active node in that group with the most free disk. A node that is already in Drain Mode is not picked.
- If you set both, the node must belong to the group.
- With resource management on, select a node. The node group field is hidden.

The node runs one create at a time. Selecting a node loads the macOS version list and fills vCPU, RAM, and disk from that node's defaults. Selecting only a node group fills those hardware fields from the node the Controller would pick. The version list stays on **latest** until you select a node.

**Scheduling** starts on **Drain node**. The node waits until running VMs finish, and it does not start other VMs until this create finishes. The previous drain setting returns after the last drain create on that node finishes.

Move the switch to **Resource mode** to wait until free vCPU and RAM can fit this create. While it runs, a VM that does not fit cannot start. The previous capacity mode returns after the last resource-mode create on that node finishes. If vCPU or RAM is empty, the node reserves its Anka defaults.

#### macOS

**Source** is **Version** or **IPSW URL**.

**Version** lists macOS versions from the selected node (`anka create --list`). The node refreshes that list about every 30 minutes. Each entry shows the version, the build, and the post date. **latest** uses the newest version on that node.

An IPSW URL must use `http` or `https`, and the path must end in `.ipsw`. Do not put a username or password in the URL. The host cannot be localhost, a loopback address, a link-local address, or a cloud metadata host.

#### Template

Leave **Name** empty when a version is selected on a node. The name becomes `{version}-{build}`, for example `27.3-26C62`. An IPSW URL requires a name. Set a name yourself when you selected only a node group, because the version list is not loaded. A name cannot start with `-`, and it cannot contain spaces, `/`, `\`, or `..`.

Leave **Tag** empty to use `vanilla`. A tag cannot start with `-` or contain spaces. **Description** is stored on the tag.

**Delete existing VM on the node**, when checked, deletes a stopped VM with this exact name before create starts, when that VM is not a Controller-managed instance. The node also deletes the VM if create fails. A running VM or a managed VM is not deleted, and the create fails. When the box is clear, a failed create leaves the VM on the node, and create fails if that name already exists.

**Owner group** is required when resource management is on.

#### Hardware

vCPU, RAM (MB), and disk size fill from the node defaults. Clear a field to use Anka's default for that setting. vCPU must be a whole number of 3 or more. RAM must be a whole number of 1 or more, in MB. Disk size is a whole number with an optional `T`, `G`, `M`, or `K` suffix, such as `128G`.

#### Guest account

Leave **User** and **Password** empty to keep the `anka` / `admin` account. The password is sent to the node for this create. It is not saved with the job.

#### Network

**Mode** is `shared` (the default), `host`, `bridge`, or `disconnected`. **Bridge interface** and **VLAN ID** apply only when mode is `bridge`. VLAN ID is a whole number from 0 to 4094. See [Understanding VM networking]({{< relref "anka-virtualization-cli/getting-started/understanding-vm-networking.md" >}}).

**VM-host connections** is `local (allow)` or `no-local (prevent)`. These match `anka modify --local` and `anka modify --no-local`.

#### Port forwarding

Each rule has a name, a guest port, a host port, and an optional host IP. A blank name uses `ssh`. A blank guest port uses `22`. A blank host port lets Anka assign one from 10000. See [Port forwarding from guest to host]({{< relref "anka-virtualization-cli/getting-started/modifying-your-vm.md#port-forwarding-from-guest-to-host" >}}).

#### IP filter rules

Enter one rule per line. Each line must start with `block` or `pass`. The first match decides the packet, and the rules are stored in the template. An empty field leaves filtering off. The text can be up to 16384 bytes. See [IP Filtering Rules]({{< relref "anka-virtualization-cli/advanced-security-features.md#ip-filtering-rules" >}}).

#### Recent creations

A job moves through `pending`, `creating`, `configuring`, and `pushing`, then `done` or `error`. The percent appears after Anka reports progress. **Cancel** stops a job that has not finished. The status becomes `Stopped`.

The curved-arrow button loads that job's options into the form. Type the guest password again if you set one.

The × button removes a finished job, including its debug log and screenshots. A failed create can show **Debug log** and screenshot buttons when those files were stored.

If the push succeeds but the node cannot delete the local VM, the job is done and the panel shows the delete error.

With resource management on, the list shows jobs for your owner groups.
