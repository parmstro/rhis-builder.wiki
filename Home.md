# Start Here

Fork it. Clone it. Configure it. Test it. Change it. Commit it. Create a PR.

***


In this wiki we will show how to get started with the rhis group of repositories.

To understand how to use these repositories it is important to understand how they are arranged and why. The Red Hat Infrastructure Standard (RHIS) is an opinionated model describing how to use Red Hat Management Tooling and Red Hat Enterprise Linux _efficiently_ to create an automated, secure, maintainable RHEL deployment, at scale, in a hybrid multi-cloud environment. The Red Hat Infrastructure Standard Adoption Model (RH-ISAM) is an implementation framework designed to foster the necessary gitOps “muscle memory” within an organization to ensure the successful implementation of the Red Hat Infrastructure Standard. If you are a Red Hat customer and want to have a presentation to a larger audience at your organization on the Red Hat Infrastructure Standard or the adoption model, reach out to your Red Hat Account Solution Architect; they will be happy to arrange it.

This wiki is about the "thing" - the RHIS. We will tangentially discuss the "process", however, that is really dependent on your organization and how you consume the repositories.

> **ASIDE:** There are many ways to get where you want to be. One of the goals of rhis-builder is to allow you to start anywhere. As of this writing, we are showing the bare metal + hypervisor bootstrap model. Really, it doesn't matter. You could manually deploy two systems on any cloud and get going, but we all know that there is more to it that just that. There are infrastructure and meta components to create in any cloud. Most clouds adhere to a Landing Zone model. The developers on rhis-builder also are working with the cloud providers to describe thes landing zone models for RHEL. An example is the [Azure RHEL Landing Zone Accelerator](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/app-platform/azure-red-hat-enterprise-linux/landing-zone-accelerator) on the Azure Cloud Framework site.   
We are providing repositories to allow for the building of Landing Zones in each of the major clouds and then to bootstrap the initial nodes for the RHIS within that cloud. (If your cloud isn't represented, please open an issue under rhis-builder-provisioner). Today you will find rhis-builder-azurelz, rhis-builder-awslz and rhis-builder-googlelz repositories. In the coming months you well see these repositories flesh out and help you implement the cloud recommended landing zone framework ala RHIS.


***

## The environment in which this was built. 

All of the code here was built using the [NUCLabv3 infrastructure](https://github.com/parmstro/NUCLabv3) as a starting point.

<img src="images/InitialConditions.png">
Figure1: This represents the initial lab configuration under which the model was created and tested.

***

We will abstract the hypervisor environment down to a single representation to simplify the view. This will become the first compute resource within our Satellite configuration. We will use this for deploying virtual machine infrastructure like container hosts (tang quadlets, subscription iscovery, etc..), grafana server and other underlying services within our infrastructure. For the time being lets focus on the provisioner and the bootstrap environment. See Figure 2 below.

<img src="images/ComputeResource1.png">
Figure2: Identifying the first compute resource components.

***

**Next: [Overview](1.-rhis‐builder‐provisioner-Overview)**