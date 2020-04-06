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
* DSF_AI_Fabric_Email_Classification

If you don't want to auto-arm anything, please enter _DSF_Insights_ for now

## Registering for presales demo
Go to our secret demo URL and sign up for an account, then notify an admin that you would like access.

## Provisioning the VM
1. Select **Environment Templates** on the left-hand side menu
2. Look for Presales Demo and click the **Show Template** button
3. Values
    1. User (your user)
    2. Expiration time in minutes (up to you, but keep in mind these should be discarded after use, so no longer than a day)
    3. username: windows login, your choice but don't use fancy characters
    4. password: windows password, your choice
    5. ms_account_user: the MS account e-mail from above
    6. ms_account_pw: the MS account PW from above
    7. autoarm_processes: see **Choose demos to warm up**, by default you can choose DSF_Insights
4. Wait for 30 minutes. The demo VM will appear under **My Environments** immediately, but not be ready yet
5. When it's ready, you can click on Connection Details in the Actions column to copy the machine name
6. Connect to the machine using RDP

## Outlook setup
Outlook is automatically configured using the e-mail address from step 1

# Orchestrator setup
Each demo machine automatically gets its own folder in our Presales Orchestrator. This folder contains a number of one-click demos that you can execute from the robot tray alongside some resources such as assets. 

You can open Orchestrator by executing the Orchestrator_Login workflow from Assistant

# Running demos
Some out of the box demos are available in Assistant. You should be able to run these directly from there without having to go to Studio. The source code is usually made available in the C:\UiPath\demos folder but it may be slightly out of sync in some cases

* Invoice2SAP (download invoice from e-mail attachments, digitize using Document Understanding ML solution, validate and enter into SAP) - when the settings form shows, please mark only those e-mails as unread that you want to digitize
* DSF_Insights (open insights and create a user if necessary)
* DSF_AI_Fabric_Email_Classification (move a bunch of customer complaint e-mails into subfolders

Other demos are meant to be run interactively using Studio. These are downloaded from github to the C:\UiPath\demos folder when the VM is provisioned.

* Golden demon (a collection of smaller demos)

As things may sometimes break unexpectedly, it is recommended to familiarize yourself and test all demos before showing them to customers.