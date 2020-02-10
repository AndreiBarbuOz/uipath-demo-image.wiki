# Requirements
## Demo flow
As some preparation is usually required for demos, these are supported by special run modes. In general, a demo will go through the following steps:
1. **Arm**: run once for your VM instance. This sets up things like accounts, etc.
2. **Prepare**: executed before each demo run. This creates demo data, e.g. creating e-mails
3. **Run**: actual demo execution
4. **Cleanup**: executed after each run. Remove any side effects due to demo execution so preparation can be run again to achieve the same result.
5. **Disarm**: executed once for the VM instance. Clean up any side-effects created in the arming phase or demo execution (such as e-mails being added to your exchange profile)

### Arming mode
To support this, demos must have an in argument called `Mode`. This argument, if set to `arm`, will execute the arming code **only**. This is important because users can choose to automatically run a number of demos in arming mode during VM provisioning, which will execute the process with a parameter of `{'Mode':'arm'}`

During normal execution, the process should check whether it has already been armed, and also execute the arming code prior to execution if that is not the case. Whether a demo has been armed or not should be stored in the local config (see below) as a simple boolean value, e.g. `"MyDemo_Init": true`

### Common initialization
If multiple demos have to perform a common task, it should be extracted into an initialization task that is either automatically executed during VM provisioning, or executed during arming. Initialization tasks should make sure they only execute their actual content once by storing their state in the local config (see below) and checking whether they were already executed, as they may be called by multiple different demos.

## Local config
There is a config file called C:\UiPath\config\dsf.json that demos can use to communicate with each other. It stores some state from the initialization (such as the e-mail address created) and is used to store the arming state of demos.

## Disarming mode
When de-provisioning a VM, all demos are run again with `{'Mode': 'disarm'}`. This gives the demo creator the opportunity to clean up any side effects that occurred during arming or execution, such as e-mails being received, Outlook folders being created, files being written, etc.