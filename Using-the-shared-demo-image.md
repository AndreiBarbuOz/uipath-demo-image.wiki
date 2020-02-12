# Setting up a virtual machine

## Office set-up
1. Create a tenant at https://cdx.transform.microsoft.com/ if you haven't already 
    1. Click on "My Environments" in the top bar
    2. Click on "Create Tenant"
    3. Select 1 year and an appropriate region, then click on "Create Tenant" in the Microsoft 365 Enterprise Demo Content card
2. Note the e-mail address for "Demo User" and the password

## Choose demos to warm up
Some demos require a significant amount of time to set up. You can choose to run the setup automatically after the VM has been provisioned. Right now, this includes
* Invoice2SAP

## Provisioning the VM
Provide the e-mail address and password from the last step along with a list of demos to warm up to your admin. Currently, VMs are created manually on-demand, but we are working on a self-service solution.

## Connect to the VM using RDP
You get an RDP file along with Windows login information from the admin who created your machine. 

Make sure you connect using a screen resolution of 1920x1080 and leave display scaling at 100% (you can use RDP's zoom feature if you need to make the image larger). This is necessary because some demos may include image-based activities that depend on screen resolution.

## Outlook setup
Outlook is automatically configured using the e-mail address from step 1

# Orchestrator setup
Each demo machine automatically gets its own folder in our Presales Orchestrator. This folder contains a number of one-click demos that you can execute from the robot tray alongside some resources such as assets. Later, you will have the option to connect to it using the MS account credentials from step 1

# Running demos
Some demos are meant to be run interactively using Studio. These are downloaded from github to the C:\UiPath\demos folder when the VM is provisioned. Other demos are also available in the Orchestrator folder. For details, please refer to each demo's documentation. 

As things may sometimes break unexpectedly, it is recommended to familiarize yourself and test all demos before showing them to customers.