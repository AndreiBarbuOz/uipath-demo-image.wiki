# Requirements
## Demo flow
As some preparation is usually required for demos, these are supported by special run modes. In general, a demo will go through the following steps:
1. **Arm**: run once for your VM instance. This sets up things like accounts, etc.
2. **Prepare**: executed before each demo run. This creates demo data, e.g. creating e-mails
3. **Run**: actual demo execution
4. **Cleanup**: executed after each run. Remove any side effects due to demo execution so preparation can be run again to achieve the same result.

To support this, demos must have an in argument called `Mode`. This argument can have the values `arm` or `run`. Each demo will create two shortcuts, one to run the process with `Mode=arm`, the second runs the demo with `Mode=run`. The prepare and cleanup steps are part of the normal demo execution process.

## Local config
There is a config file called dsf.json that demos can use to communicate with each other. Common arming tasks, such as creating an SAP account, should be extracted into a common prep process that can store its state in dsf.json and only run the arming steps if necessary.