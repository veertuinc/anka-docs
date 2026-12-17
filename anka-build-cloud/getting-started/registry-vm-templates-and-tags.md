---
title: "Registry VM Templates and Tags"
weight: 4
---

### VM Templates and Tags

{{< include file="_partials/anka-build-cloud/vm-templates.md" >}}

### Create a template from the Controller {#create-template}

{{< include file="_partials/anka-build-cloud/whatsnew/1.53.0/create-template/create-a-template-from-the-controller.md" >}}

#### Node

{{< include file="_partials/anka-build-cloud/whatsnew/1.53.0/create-template/node.md" >}}

#### macOS

{{< include file="_partials/anka-build-cloud/whatsnew/1.53.0/create-template/macos.md" >}}

#### Template

{{< include file="_partials/anka-build-cloud/whatsnew/1.53.0/create-template/template.md" >}}

#### Hardware

{{< include file="_partials/anka-build-cloud/whatsnew/1.53.0/create-template/hardware.md" >}}

#### Guest account

{{< include file="_partials/anka-build-cloud/whatsnew/1.53.0/create-template/guest-account.md" >}}

#### Network

{{< include file="_partials/anka-build-cloud/whatsnew/1.53.0/create-template/network.md" >}}

#### Port forwarding

{{< include file="_partials/anka-build-cloud/whatsnew/1.53.0/create-template/port-forwarding.md" >}}

#### IP filter rules

{{< include file="_partials/anka-build-cloud/whatsnew/1.53.0/create-template/ip-filter-rules.md" >}}

#### Recent creations

{{< include file="_partials/anka-build-cloud/whatsnew/1.53.0/create-template/recent-creations.md" >}}

## Build templates from thin tags

Anka 3.10.0 and later can pull tools onto a VM as thin tags from an OCI registry. The Controller cannot pull OCI tags, full or thin, but it can use a template that you build from them:

1. On a producer host, pull the macOS base tag from the Anka Registry. Use `--shrink` when that VM already has thin tags from an earlier build.
2. Pull each thin tag onto that VM, in order.
3. Push the finished VM to the Anka Registry.

The Anka Registry stores the result as a full tag, and the Controller uses it like any other template. See [Combining both registries]({{< relref "templates-and-registries/combining-both-registries.md" >}}). To move your current templates step by step, see [Moving to OCI tags]({{< relref "templates-and-registries/moving-to-oci-tags.md" >}}).

## Replacing a Template in the Registry but keep its Name and UUID

Sometimes you'll want to replace an existing VM Template in the Registry with a brand new one instead of pushing a new tag with minor changes to the original Template. This is useful to fix a UUID/Template for each Team that will use VM Templates with their own dependencies installed inside. There are some important things to understand though:

- A VM Template's Tags in the Registry are versioned starting with 0 (the original tag pushed) and increase with subsequent pushes (1, 2, 3, etc).
- If Tag 0 and 1 exist, 0 cannot be deleted without deleting 1 as well. This same thing applies to three tags like 0, 1, 2, and deleting 1 will delete 2 but keep 0.

An OCI registry leaves the other tags in place. With tags `v1`, `v2`, and `v3`, deleting `v2` leaves `v1` and `v3`. See [Delete one tag]({{< relref "templates-and-registries/using-an-oci-registry/_index.md#delete-one-tag" >}}).

In the situation of Tag 0 being the only tag for a Template, and then wanting to replace it, you'll want to do the following:

1. Create an empty VM using `anka create TeamA`.
2. Push this to the Registry with `anka push TeamA --tag empty`

You will now have an empty VM in the registry, not consuming any space, but with a specific UUID (`8cdd7656-9d84-4c7b-bcd2-8f541ad9be11` for example). You can now push a second VM (with a totally different UUID) on top of the one in the Registry and have it adopt `8cdd7656-9d84-4c7b-bcd2-8f541ad9be11` as its UUID:

```bash
anka push --remote-vm TeamA {NEW_VM_NAME} --tag V1
```

Now if you want to replace Tag V1 with a new VM, but have it be under the same name, UUID, and even Tag name, you can revert the previous version with `anka registry revert TeamA` and push.

{{< hint warning >}}
Avoid reverting Tag 0 as it will delete the entire Template from the Registry.
{{< /hint >}}

{{< hint warning >}}
The `--remote-vm` CLI option can be dangerous as pushing a completely independent VM on top of another can orphan previous tags (if it has data) and cause your Registry to run out of disk space. Be sure to revert before pushing.
{{< /hint >}}