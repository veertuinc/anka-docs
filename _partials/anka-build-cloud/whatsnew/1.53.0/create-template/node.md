Select a node, a node group, or both.

- The node must be online. Offline nodes stay in the list and cannot be selected. A node in Drain Mode can be selected.
- **Node group** is shown when node groups are enabled and resource management is off. If you select only a group, the Controller picks the active node in that group with the most free disk. A node that is already in Drain Mode is not picked.
- If you set both, the node must belong to the group.
- With resource management on, select a node. The node group field is hidden.

The node runs one create at a time. Selecting a node loads the macOS version list and fills vCPU, RAM, and disk from that node's defaults. Selecting only a node group fills those hardware fields from the node the Controller would pick. The version list stays on **latest** until you select a node.

**Scheduling** starts on **Drain node**. The node waits until running VMs finish, and it does not start other VMs until this create finishes. The previous drain setting returns after the last drain create on that node finishes.

Move the switch to **Resource mode** to wait until free vCPU and RAM can fit this create. While it runs, a VM that does not fit cannot start. The previous capacity mode returns after the last resource-mode create on that node finishes. If vCPU or RAM is empty, the node reserves its Anka defaults.
