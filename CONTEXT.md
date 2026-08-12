# Talos Cluster Automation

Ansible-orchestrated build of a Talos Kubernetes cluster on vSphere: Terraform provisions VMs, Talos configures them as machines, and the result is bootstrapped into a Kubernetes cluster.

## Language

### Cluster topology

**Cluster**:
The Talos/Kubernetes cluster this repo builds and manages end to end.
_Avoid_: using "cluster" alone for the vCenter compute cluster — always qualify that as "compute cluster".

**Compute cluster**:
The vCenter resource pool (`vsphere_cluster`) that VMs are provisioned into. A vSphere concept, unrelated to the Talos cluster.
_Avoid_: cluster (bare)

### Compute layers

Three layers, same physical box, each with its own vocabulary:

**VM**:
The vSphere object created by Terraform — the provisioning-layer view, before Talos or Kubernetes see it.
_Avoid_: machine, node (when specifically talking about the vSphere resource)

**Machine**:
The Talos-layer view of a VM — the thing a Talos machine configuration (control plane or worker) is applied to.
_Avoid_: VM, node (when specifically talking about Talos config)

**Node**:
The Kubernetes-layer view of a machine — what kubectl and the scheduler see once it has joined the cluster.
_Avoid_: VM, machine (when specifically talking about the Kubernetes object)

### Trust configuration

**TrustedRootsConfig**:
A Talos machine-config document that adds the enterprise CA to a node's general OS trust store.
_Avoid_: "registry trust config", or "trust config" used loosely for either this or RegistryTLSConfig

**RegistryTLSConfig**:
A Talos machine-config document that trusts the enterprise CA specifically for TLS to one named private container registry endpoint (`registry_tls_endpoint`).
_Avoid_: TrustedRootsConfig, "trust config" used loosely for either

### Image pipeline

Four stages, four distinct words:

**Image**:
The Talos OS image built by Image Factory for a given schematic ID and Talos version.
_Avoid_: OVA, template (later pipeline stages)

**OVA**:
The packaged form of an image, uploaded to vCenter.
_Avoid_: image, template

**Template**:
The vCenter VM template created from an uploaded OVA (`vsphere_template_cp` / `vsphere_template_worker`); Terraform clones it to create VMs.
_Avoid_: OVA, image
