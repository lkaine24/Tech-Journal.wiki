In this lab the goal was to create 6 functions that could do several different operations on VM's. I chose to automate HyperV with powershell.

# Read-Only Functions

## Get Info
```
function getinfo {

    $vms = Get-VM

    Write-Host "--------------------"

    foreach ($vm in $vms) {

    $vm_name = $vm.Name.ToString()
    $vm_net = $vm.NetworkAdapters.IPAddresses
    $vm_state = $vm.State

    Write-Host "Name: $vm_name"
    Write-Host "NetInfo: $vm_net"
    Write-Host "PowerState: $vm_state"
    Write-Host "--------------------"

}
}
```

## Extra Info
```
function extrainfo {

    $vms = Get-VM | Select-Object *

    Write-Host "--------------------"

    foreach ($vm in $vms) {

    # Grab info
    $vm_name = $vm.Name.ToString()
    $vm_id = $vm.VMId
    $vm_status = $vm.Status
    $vm_generation = $vm.Generation
    $vm_uptime = $vm.Uptime
    $vm_config = $vm.ConfigurationLocation

    # Write info to terminal
    Write-Host "Name: $vm_name"
    Write-Host "Id: $vm_id"
    Write-Host "Status: $vm_status"
    Write-Host "Generation: $vm_generation"
    Write-Host "Uptime: $vm_uptime"
    Write-Host "Config Location: $vm_config"
    Write-Host "--------------------"

}
}
```

# Other Functions

## Function 1: Power On

```
function poweron($filter) {

    Start-VM $filter

    Write-Host "$vm_name started!"

}
```

## Function 2: Power Off

```
function poweroff($filter) {

    Stop-VM $filter

    Write-Host "$vm_name stopped!"

}
```

## Function 3: Snapshot

```
function snapshot($filter) {

    $snap_name = Read-Host "What would you like to name this snapshot"

    Checkpoint-VM -Name $filter -SnapshotName $snap_name

}
```

## Function 4: Restore Snapshot

```
function restore($filter) {

    Write-Host "Current Snapshots:"

    $snaps = Get-VMSnapshot -VMName $filter | Select-Object VMName, Name

    Write-Host $snaps.Name

    $snap_name = Read-Host "Which snapshot would you like to restore to?"

    Restore-VMSnapshot -Name $snap_name -VMName $filter

}
```

## Function 5: Change CPU count

```
function changecpu($filter) {

    $currentcpucount = Get-VMProcessor $filter | Select-Object -Expand Count

    Write-Host "The current CPU count for $filter is $currentcpucount."

    $cpucount = Read-Host "How many processors would you like to allocate to this machine?"

    Stop-VM $filter

    Set-VMProcessor $filter -Count $cpucount

    Start-VM $filter

    $newcpucount = Get-VMProcessor $filter | Select-Object -Expand Count

    Write-Host "The new CPU count for $filter is $newcpucount"

}
```

## Function 6: Switch Network Adapters

```
function switchadapters($filter) {

    $currentadapter = Get-VMNetworkAdapter $filter | Select-Object -Expand SwitchName

    $available = Get-VMSwitch | Select-Object -Expand Name

    Write-Host "Current VM Adapter:"
    Write-Host $currentadapter

    Write-Host "Available Adapters:"
    Write-Host $available

    $newadapter = Read-Host "Which Adapter would you like to switch to?"

    Write-Host "Switching Network Adapters..."

    Get-VM $filter | Get-VMNetworkadapter | Connect-VMNetworkadapter -SwitchName $newadapter

}
```

Look at the full script [here](https://github.com/lkaine24/Tech-Journal/blob/master/SYS350/milestone13.ps1)