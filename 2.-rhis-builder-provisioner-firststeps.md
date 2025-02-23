# rhis-builder-provisioner - First Steps

#### ASSUMPTIONS:
You know linux. You know git. You have done a bit of reading on Identity Management, Satellite, ImageBuilder, understand why you might want them. You have investigated the other projects, watched a couple of videos, and generally gotten yourself knowledgable about the RHIS and the RHISAM. You have assembled the necessary hardware and software. You have decided this is the right thing for you and you are ready to jump in. If you haven't, please, stop here and go do that. It *will* save you time.


## First Steps
OK. 

The first step is to log in to your provisioner server and clone the rhis-builder-provisioner repository. Review the variable file examples and edit the files to meet your requirements. This wiki is written with the assumption that you do not have an identity source or dns source for your RHIS environment. We will update the hosts file on the system to ensure that we can reference the inital bootstrap nodes. Modify the environment, or skip some of the steps if you have these already. 

Next, run the provisioner_pre role to ensure the environment has the proper dependencies installed.

Lastly, run the provisioner_create_bootstrap role. This will either:

1) Create a minimal image for each of the idmprimary and satellite systems using the cloud based image builder and download them to the provisioner, or
2) Generate the ks.cfg file for the idmprimary and satellite systems to use with the default rhel 9 dvd iso to provision the idmprimary and satellite systems. 

<img src="images/GenerateImageOrKS.png">
Figure1: This represents the basic steps to deploy the inital mimimal RHEL install for .

***