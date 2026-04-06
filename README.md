Lab #4: Alerts and Automation Accounts
## Summary

This lab used Azure Automation, Azure Monitor, and Action Groups to automatically manage a virtual machine based on performance conditions. A CPU-based alert was configured so that when the average CPU usage of the virtual machine exceeded a defined threshold (e.g., greater than 5%), the alert would be triggered.

Once triggered, the alert activated an action group that executed a PowerShell runbook in an Automation Account. The runbook used a managed identity to connect to Azure, checked the VM’s tag, and stopped the virtual machine if the tag matched the specified condition.

This lab demonstrated how monitoring, alerting, and automation can work together to automatically respond to system conditions and improve cloud resource management.

## Main Tasks for Azure:
1.	Create Virtual Machine based on these settings:
a.	Region: east US 2
b.	Availability options: no infrastructure redundancy required
c.	Security type: Standard
d.	Image: Ubuntu server 24.04 LTS
e.	VM Architecture:  X64
f.	Size: standard B1s ( should be around $3.80 a month)
g.	Public inbound ports: None
h.	OS disk type: standard SSD(locally redundant storage)
i.	no load balancers or NIC network security groups are necessary
j.	Create a meaningful tag and value                                                                                                       /10

2.	Create alert rule and corresponding action group for virtual machine created in step 1, if Percentage CPU goes over certain metric stop the virtual machine 
                                                                                       /6
3.	Create an Automation account                                                                                                                         /1
4.	Create a runbook in powershell in the automation account                                                                         /1
5.	Edit the code so that it will stop the virtual machine you created in Step 1 if it has a specific tag and test the code to see if it stops the virtual machine                                                                                               /6
6.	After demo delete all resources and policies created                                                                                   /1
Total: /23

## Screenshots:
Step 1:
Include screenshots that display each of those settings being selected and the virtual machine being created
 
 ![alt text](image.png)
 ![alt text](image-1.png)
 ![alt text](image-2.png)
 ![alt text](image-3.png)

Step 2:
Include screenshots of alert rule being created for the virtual machine, with logical aggregation type, operator, threshold value and checks. Also, include the screenshots of the action group being created in the correct region, and selecting the correct action group which has a built-in functionality that will let you stop the virtual machine.
 
 ![alt text](image-4.png)
 ![alt text](image-5.png)
 ![alt text](image-6.png)
 ![alt text](image-7.png)

Step 3:
Include screenshots showing you have created the automation account in the same region as all other resources (East US 2)
 ![alt text](image-8.png)


Step 4:
Include screenshots displaying the creation of a runbook that uses powershell 5.1  as the runtype and version.
 ![alt text](image-9.png)

Step 5:
Include screenshots of the final code, of you selecting test pane and testing the code to see if it works and stops the virtual machine, and final screenshot of the stopped virtual machine you created in step 1
 ![alt text](image-10.png)
param(
    [string]$ResourceGroupName = "YOUR-RG-NAME",
    [string]$VMName = "YOUR-VM-NAME",
    [string]$TagName = "AutoStop",
    [string]$TagValue = "Yes"
)

Disable-AzContextAutosave -Scope Process | Out-Null

try {
    $AzureContext = (Connect-AzAccount -Identity).Context
    Set-AzContext -SubscriptionId $AzureContext.Subscription.Id | Out-Null
}
catch {
    Write-Output "Managed identity login failed."
    throw
}

$vm = Get-AzVM -ResourceGroupName $ResourceGroupName -Name $VMName

if ($null -eq $vm) {
    Write-Output "VM not found."
    exit
}

if ($null -eq $vm.Tags) {
    Write-Output "No tags found on this VM. VM will not be stopped."
    exit
}

if ($vm.Tags.ContainsKey($TagName) -and $vm.Tags[$TagName] -eq $TagValue) {
    Write-Output "Matching tag found: $TagName=$TagValue"
    Write-Output "Stopping VM $VMName ..."
    Stop-AzVM -ResourceGroupName $ResourceGroupName -Name $VMName -Force
    Write-Output "Stop command sent."
}
else {
    Write-Output "Tag does not match. VM will not be stopped."
}
 
 ![alt text](image-11.png)
 ![alt text](image-12.png)
 ![alt text](image-14.png)


Step 6:
Screenshot showing resources have all been deleted or just delete resource group
  
  ![alt text](image-15.png)
Some students are having issues with this lab and if that's the case, please show the screenshots of the errors creating the automation account, and do this lab below.
Main Tasks for Azure
1.	In a GitHub repo, you can add just  a simple html file, or also CSS file and anything else needed for a web application, you want       /6
2.	Create a static web app select Free as plan type and link to your GitHub account                                                                               /2
3.	Ensure that in your GitHub repo a workflows folder was created and there is a .yml file                                                                      /2
4.	Click to go to your new site(this may take a couple of minutes for it to be deployed)                                                                           /1
5.	Update the html file in repo change the name or add something to it                                                                                                   /2
6.	Confirm that site get automatically updated with new change                                                                                                              /1
7.	Delete resources                                                                                                                                                                                 /1
 
Step 1:
Screenshot of html file content in repo and all other files, provide link but make sure I have access
Step 2:
Screenshot must show the process of creating static web app, show that free plan was selected and that github account was linked and repo name selected
Step 3:
Screenshot should show that workflow folder was added to repo and content of .yml file
Step 4:
Screenshot of the  site
Step 5:
Screenshot of the file you’ve updated, so I can view the difference.
Step 6:
Screenshot of new site showing the change.
Step 7:
Resources being deleted, or resource group being deleting, show either no resources available or confirmation of deletion of resources

