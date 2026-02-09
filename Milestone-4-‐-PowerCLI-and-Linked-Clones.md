## Cloning script

```
$vm = Get-VM -Name "<name of the vm you want to clone>"
$snapshot = Get-Snapshot -VM $vm -Name "<name of the base snapshot from before>"
$vmhost=Get-VMHost -Name "192.168.3.217"
$ds = Get-DataStore -Name "datastore1"
$linkedClone = "{0}.linked" -f $vm.name
$linkedvm = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
$newvm = New-VM -Name "<name of the base>" -VM $linkedvm -VMHost $vmhost -Datastore $ds
$newvm | New-Snapshot -Name "Base"
$linkedvm | Remove-VM
```
<p>Repeat for each vm you need to make a base for.</p>
