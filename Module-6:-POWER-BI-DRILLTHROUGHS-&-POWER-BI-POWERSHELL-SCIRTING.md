In this module an enhancement was made to the homework file from assignment 5.
A drill through page was added to the pbix file.

The source page was the HW5_Top10 page, and the destination was the HW6_DrillThrough page.

There were some issues in setting up the drill through, the exact same measures must be used
on the source and destination.

Later in the assignment I got to dabble with PowerShell scripts that queried the PowerBI service 
and return information regarding the last time a report was refreshed.

Microsoft offers an online tool where you provide the groupID, and datasetID of a report
and information related to its refresh gets returned in JSON format.

Going further with PowerShell, I was able to setup a PowerShell script that returned a list of reports in a 
workspace.

The script was created with the help of ChatGPT.

The MicrosoftPowerBIMgmt cmdlet is indespensible in querying the PowerBI service.

It will come in handy in investigating issues related to reports.

The module is composed of several submodules, including:

* MicrosoftPowerBIMgmt.Profile (authentication)
* MicrosoftPowerBIMgmt.Workspaces
* MicrosoftPowerBIMgmt.Reports
* MicrosoftPowerBIMgmt.Data
* MicrosoftPowerBIMgmt.Capacities
* MicrosoftPowerBIMgmt.Admin

Some of the automation tasks that could be used with this cmdlet might be:
* -getting a list of reports in a workspace
* -setting up authentication for users
* -getting a list of users
* -publishing a PBIX file
* -refreshing a dataset

I plan to spend a bit of time investingating this cmdlet further.