---
date: 2026-12-16T00:00:00-00:00
title: "Where Anka Runs"
linkTitle: "Where Anka Runs"
weight: 2
description: >-
  Deployment boundaries for self-hosted Anka enterprise software: where each
  component runs, what stays inside your network, and which outbound
  connections Anka makes.
---

{{< include file="_partials/what-is-anka/_self-hosted.md" >}}

This page summarizes where each Anka component runs, what data stays inside your environment, and when Anka makes outbound network connections.

## Where each component runs

| Component | Where it runs |
| --- | --- |
| **Anka Virtualization CLI** | Installed on macOS hosts you operate: on-premises Macs behind your firewall, rented Macs, developer workstations, or AWS EC2 Mac instances in your own AWS account. |
| **Anka Build Cloud Controller and Registry** | Deployed on infrastructure you operate as [standalone macOS binaries]({{< relref "anka-build-cloud/getting-started/setup-controller-and-registry-mac.md" >}}), [Docker containers]({{< relref "anka-build-cloud/getting-started/setup-controller-and-registry.md" >}}), or with the [Helm chart on Kubernetes](https://github.com/veertuinc/helm-charts/tree/main/charts/anka-build-cloud). |
| **Anka Build Nodes** | Macs you operate with the Anka Virtualization package installed and joined to your Controller. |
| **Registry storage (optional object backends)** | Local storage on your Registry host by default, or an [S3 bucket]({{< relref "anka-build-cloud/configuration-reference.md" >}}) or [Azure Blob Storage]({{< relref "anka-build-cloud/registry-azure-blob-storage.md" >}}) account that you own and configure. |

## What stays in your environment

Because you install and operate every runtime component on your own infrastructure, the following stay inside your environment and are never hosted or stored by Veertu:

- **VM templates and tags** stored in your Anka Registry or your private OCI registry
- **Running macOS VMs** and ephemeral CI/CD build and test environments
- **Source code, build artifacts, and CI job data** processed inside your VMs and pipelines
- **Controller, Registry, and node logs** stored on your infrastructure
- **Credentials and identity data** managed by your own identity provider (IdP) and authentication configuration

## Outbound network connections

Anka is self-hosted software, not a Veertu-hosted service, and it does not upload VM contents, source code, or build logs to Veertu. Outbound connections occur only in the following cases:

- **License activation and automatic renewal:** Running `anka license activate` and automatic commercial license extension contact `licensing.veertu.com` (see [Licensing]({{< relref "licensing.md" >}}) and [Unable to activate license]({{< relref "faqs.md#unable-to-activate-license" >}})). This communication validates and extends the license key only. It does not upload VM contents, source code, or build logs.
- **Registry pulls you initiate:** Pulling images or thin [OCI tags]({{< relref "templates-and-registries/using-an-oci-registry/oci-tags.md" >}}) from an external registry—including public OCI registries such as Homebrew bottles on `ghcr.io` or models on `hf.co`—happens only when you run those commands or configure those sources.
- **Cloud accounts and integrations you configure:** Any traffic to storage buckets, AWS EC2 Mac instances in your own AWS account, CI/CD platforms, or identity providers that you configure.

## Internal security controls

To secure your self-hosted deployment inside your network, see:

- [Advanced Security Features (Cloud)]({{< relref "anka-build-cloud/Advanced Security Features/_index.md" >}}) for HTTPS/TLS, OIDC/SSO, mTLS certificate authentication, UAK+TAP programmatic access, and role and resource authorization on the Controller and Registry you run.
- [Advanced Security Features (CLI)]({{< relref "anka-virtualization-cli/advanced-security-features.md" >}}) for VM-to-VM and VM-to-host isolation, ARP spoofing prevention, and per-VM IP filtering rules.
