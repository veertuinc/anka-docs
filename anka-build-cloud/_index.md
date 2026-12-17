---
title: "Anka Build Cloud"
weight: 5
description: >-
  Self-hosted orchestration software you install on your own infrastructure to
  manage Anka VM templates and tags, run macOS VMs for CI/CD, and operate the
  Anka Controller, Registry, and nodes.
---

## What is the Anka Build Cloud?

{{< include file="_partials/what-is-anka/_self-hosted.md" >}}

Anka Build Cloud is software you install on your own infrastructure to store and manage [Anka VM Templates and Tags]({{< relref "anka-virtualization-cli/getting-started/creating-vms/vm-clones-and-tags.md" >}}) in a central repository, orchestrate on-demand (or persistent) macOS VMs for your CI/CD or developers, and view usage and logs. It gives macOS teams a container-like workflow while keeping every component inside your environment. See [Where Anka runs]({{< relref "where-anka-runs.md" >}}) for deployment boundaries and outbound network details.

{{< hint info >}}
Anka Build components support heterogeneous build nodes; You can connect both Anka 2 (intel processors) and Anka 3 (apple processors) nodes to your Build Cloud Controller/Registry.
{{< /hint >}}

![High level architecture]({{< siteurl >}}images/anka-build/anka-build-cloud.webp)

### Anka Controller

This is a self-hosted web UI and REST API that you deploy to manage VM Instances and [VM Templates and Tags]({{< relref "anka-virtualization-cli/getting-started/creating-vms/vm-clones-and-tags.md" >}}).

### Anka Registry

This is a self-hosted repository that you deploy to store and distribute your Anka [VM Templates and Tags]({{< relref "anka-virtualization-cli/getting-started/creating-vms/vm-clones-and-tags.md" >}}).

### Anka Virtualization Nodes

These are macOS hosts you operate with our [Virtualization software]({{< relref "anka-virtualization-cli/_index.md" >}}) installed to run the VMs that you launch from the Controller (or through your CI/CD software). Once joined to the Controller, it will start an agent on the node to communicate and pull tasks from the controller queue.

---

{{< hint info >}}
Several of our [CI/CD Plugins and Integrations]({{< relref "plugins-and-integrations/_index.md" >}}) require the Controller REST API.
{{< /hint >}}
