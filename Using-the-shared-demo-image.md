# Setting up a virtual machine
The first step is to set up a machine (currently done manually in Azure)
## Connect to the VM using RDP
You get the username and password from the admin who created your machine. 

Make sure you connect using a screen resolution of 1920x1080 and leave display scaling at 100% (you can use RDP's zoom feature if you need to make the image larger). This is necessary because some demos include image-based activities that depend on screen resolution.
## Office set-up
1. Create a tenant at https://cdx.transform.microsoft.com/ if you haven't already (My Environments -> Create Tenant)
2. Note the e-mail address and password
3. Open Excel on the demo VM
4. Activate it using the info from step 2
## Outlook set-up
Open outlook and connect the e-mail address from **Office set-up**
## Chrome set-up
* Open Chrome and enable the UiPath extension
* Go to google.com and set your search language to English if necessary

# Running demos
Most demos are meant to be run using Studio. These are downloaded from github to the C:\UiPath\demos folder when the VM is provisioned. Other demos are available in the environment the robots are connected to automatically, these can be run from Orchestrator or from the Robot Tray depending on the demo.

Make sure you run all demos you would like to show at least once before presenting them to a customer so the dependencies are downloaded. 