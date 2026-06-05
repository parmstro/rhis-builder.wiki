# Start Here

In this wiki we will show how to get started with rhis-builder.

To understand how to use the container and its underlying repos, it is important to understand how they are arranged and why. 

The Red Hat Infrastructure Standard (RHIS) is an opinionated model describing how to use Red Hat Management Tooling and Red Hat Enterprise Linux _efficiently_ to create an automated, secure, maintainable RHEL deployment, at scale, in a hybrid multi-cloud environment. The Red Hat Infrastructure Standard Adoption Model (RH-ISAM) is an implementation framework designed to foster the necessary gitOps “muscle memory” within an organization to ensure the successful implementation of the Red Hat Infrastructure Standard. If you are a Red Hat customer and want to have a presentation to a larger audience at your organization on the Red Hat Infrastructure Standard or the adoption model, reach out to your Red Hat Account Solution Architect; they will be happy to arrange it.

This wiki is about the "thing" - the RHIS. We will tangentially discuss the "process" - the RHIS Adoption Model, however, that is really dependent on your organization and how you consume the repositories.

> **ASIDE:** There are many ways to get where you want to be. One of the goals of rhis-builder is to allow you to start anywhere. As of this writing, we are showing the bare metal + hypervisor bootstrap model. Really, it doesn't matter. You could manually deploy two systems on any cloud and get going, but we all know that there is more to it that just that. There are infrastructure and meta components to create in any cloud. Most clouds adhere to a Landing Zone model. The developers on rhis-builder also are working with the cloud providers to describe these landing zone models for RHEL. An example is the [Azure RHEL Landing Zone Accelerator](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/app-platform/azure-red-hat-enterprise-linux/landing-zone-accelerator) on the Azure Cloud Framework site. We will develop landing zone code as we go along to ensure that we can deliver the foundations on which you will run your RHIS infrastructure.

***

## The environment in which this was built. 

All of the code here was built using the [NUCLabv3 infrastructure](https://github.com/parmstro/NUCLabv3) as a starting point. Our development lab has 3 of these that function as independent data centres and the network has active uplinks to multiple hyperscalers.

<img src="images/InitialConditions.png">
Figure1: This represents the initial lab configuration under which the model was created and tested.

***

The RHIS uses Red Hat Enterprise Linux (RHEL) as its core. We implement Red Hat Identity Management (IdM), included with RHEL, to provide authentication, policy, certificate services, DNS, vaulting and integration services for the RHIS infrastructure. IdM is capable of scaleable write-anywhere replication strategy to eliminate single points of failure and data loss, as well as providing localized access for performance and load balancing. An IdM primary server is the first system to be implemented in a typical RHIS build out. It provides many of our base services.

Next we need secure content and provisioning capability. This is provided by Red Hat Satellite. Modern Red Hat Satellite (6.17+) is capable of providing rpm, file, container, and ansible content securely from the Red Hat CDN and any other 3rd party source (e.g. Microsoft, Github, Fedora EPEL, etc..) to allow you to deliver authenticated content to your RHIS systems. Satellite also supports the discovery and network base provisioning of baremetal systems and the network or image based provisioning virtual systems on supported hypervisors and cloud platforms. RHIS can configure and use any compute resource and compute profiles supported by Satellite. With a Satellite primary server fully configured, we can create resources anywhere that you need. 

The rhis-provisioner container uses the configuration templates to install *and* fully configure the IdM primary server and the Satellite primary server. This "binary bootstrap" method enables you to build the remainder of your environment from these two instances. If you are limited on VMs or systems, you can use the IdM primary system as the location that you run the rhis-provisioner container from, or you can run it from your workstation. For production deployments, we recommend that you create a dedicated provisioner VM or system to run from. This allows for clean separation of security, roles, etc.. 

For our sample environment, we start with bare metal and hypervisor. This could just as easily be two cloud instances and a cloud compute resource target, or any scale that you want.

For discussion, we abstract the hypervisor environment down to a single representation to simplify the view. This hypervisor platform will become the first compute resource within our Satellite configuration. We will use this for deploying virtual machine infrastructure like container hosts (tang quadlets, subscription Discovery, etc..), grafana server and other underlying services within our infrastructure. For the time being lets focus on the provisioner node and the bootstrap environment. See Figure 2 below.

<img src="images/ComputeResource1.png">
Figure2: Identifying the first compute resource components.

***

**Next: [Overview](https://github.com/parmstro/rhis-builder/wiki/1.-rhis%E2%80%90builder-Overview)**