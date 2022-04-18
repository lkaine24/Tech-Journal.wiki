## Creating a Linked Clone through the GUI

First, find the location of your virtual hard disks. You can do this by viewing your Hyper-V's settings

Right-click on your Hyper-V server within Hyper-V Manager and select "Hyper-V Settings"

Click on "Virtual Hard Disks" and the path should be displayed for you

![image](https://user-images.githubusercontent.com/54637271/163879688-d550ba27-f720-4900-a642-80777edc4afd.png)

Navigate to this location and make your parent virtual disk read-only

Next, go back to Hyper-V manager and click on Action -> New -> Hard Disk

![image](https://user-images.githubusercontent.com/54637271/163879974-35dd31b1-bc7a-4afc-bc74-0fa7c3ee6a58.png)

There are 2 things that you have to change. In the "Choose Disk Type" section, choose Differencing

Then in the "Configure Disk" section, choose the path of the parent disk that we just made read-only

Finally, just create a new VM using the new hard disk

## Interacting with HyperV with PowerShell

** Stop a VM **

`Stop-VM -Name <VM_NAME>`

** Take a checkpoint of a VM **

`Checkpoint-VM -Name <VM_NAME> -SnapshotName <SNAPSHOT_NAME>`

** Start a VM **

`Start-VM -Name <VM_NAME>`

** Switch a VM's network adapter **

Credit to https://thomasmaurer.ch/2016/01/change-hyper-v-vm-switch-of-virtual-machines-using-powershell/

Get-VM <VM_NAME> | Get-VMNetworkadapter | Connect-VMNetworkadapter -SwitchName <SWITCH_NAME>

## Automating Linked Clone creation with PowerShell

