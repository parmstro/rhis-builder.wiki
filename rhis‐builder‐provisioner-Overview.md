# rhis-builder-provisioner Overview

In the simplified view in Figure 1 below, we are outlining some of the basic components required to start building out an RHIS deployment. These are the provisioner node, console.redhat.com - the Red Hat hybrid cloud console, and our two initial nodes idm.example.ca and satellite.example.ca.

The provisioner node is the orchestration component for building the environment. It will not need to be present once the environment is complete. We will use this to store and run our ansible code repositories. The rhis-builder-provisioner repository contains the ansible code to clone the other rhis repositories, configure any dependencies, create the bootstrap images or kickstart files and run the plays that will build the environment.

Follow the Red Hat product installation guides for sizing of systems. Use the guidance to configure your variable files for system disk layout. The provisioner should be a reasonably powered laptop, or small server, with a minimum of 16GB of RAM and 256GB of SSD. Your satellite *will* need a sizable SSD/NVMe disk for content; typically, the */var* logical volume needs about 500 GiB. You will need more if you are migrating RHEL7 and RHEL8 to RHEL9. (This will be one of the sample pipelines we will create).

<img src="images/SimplifiedView.png">
Figure1: This represents the initial lab configuration under which the model was created and tested.

***
