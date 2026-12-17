Leave **Name** empty when a version is selected on a node. The name becomes `{version}-{build}`, for example `27.3-26C62`. An IPSW URL requires a name. Set a name yourself when you selected only a node group, because the version list is not loaded. A name cannot start with `-`, and it cannot contain spaces, `/`, `\`, or `..`.

Leave **Tag** empty to use `vanilla`. A tag cannot start with `-` or contain spaces. **Description** is stored on the tag.

**Delete existing VM on the node**, when checked, deletes a stopped VM with this exact name before create starts, when that VM is not a Controller-managed instance. The node also deletes the VM if create fails. A running VM or a managed VM is not deleted, and the create fails. When the box is clear, a failed create leaves the VM on the node, and create fails if that name already exists.

**Owner group** is required when resource management is on.
