## Creating a new vm

<p>Using the 480utils functions we built last week we will make a clone of vyos for the blue network.</p>

```
function New-VMFromSnapshot {
    <#
    .SYNOPSIS
        Creates a new VM from an existing VM snapshot
    
    .DESCRIPTION
        Connects to vCenter and guides user through cloning a VM from a snapshot
    
    .PARAMETER vserver
        vCenter server address (default: vcenter.derek.local)
    
    .EXAMPLE
        New-VMFromSnapshot
        New-VMFromSnapshot -vserver "vcenter.prod.local"
    #>
    
    [CmdletBinding()]
    param(
        [Parameter()]
        [string]$vserver = "vcenter.derek.local"
    )
    
    try {
        # Connect to vCenter
        Write-Host "Connecting to vCenter: $vserver" 
        Connect-VIServer $vserver -ErrorAction Stop
        
        # Select source VM
        Write-Host "`nAvailable VMs:" 
        Get-VM -ErrorAction Stop | Format-Table -AutoSize
        do {
            $srcVM = Read-Host -Prompt "Select your source VM"
            if ([string]::IsNullOrWhiteSpace($srcVM)) {
                Write-Host "VM name cannot be empty. Please try again." -ForegroundColor Red
            }
        } while ([string]::IsNullOrWhiteSpace($srcVM))
        
        # Select snapshot
        Write-Host "`nAvailable Snapshots:" 
        Get-Snapshot -VM $srcVM -ErrorAction Stop | Format-Table -AutoSize
        do {
            $snapshot = Read-Host -Prompt "Select your snapshot"
            if ([string]::IsNullOrWhiteSpace($snapshot)) {
                Write-Host "Snapshot name cannot be empty. Please try again." -ForegroundColor Red
            }
        } while ([string]::IsNullOrWhiteSpace($snapshot))
        
        # Select datacenter
        Write-Host "`nAvailable Datacenters:"
        Get-Datacenter -ErrorAction Stop | Format-Table -AutoSize
        do {
            $dc = Read-Host -Prompt "Select your datacenter"
            if ([string]::IsNullOrWhiteSpace($dc)) {
                Write-Host "Datacenter name cannot be empty. Please try again." -ForegroundColor Red
            }
        } while ([string]::IsNullOrWhiteSpace($dc))
        
        # Select VM Host
        Write-Host "`nAvailable VM Hosts:"
        Get-VMHost -ErrorAction Stop | Format-Table -AutoSize
        do {
            $VMHost = Read-Host -Prompt "Select your VM Host"
            if ([string]::IsNullOrWhiteSpace($VMHost)) {
                Write-Host "VM Host cannot be empty. Please try again." -ForegroundColor Red
            }
        } while ([string]::IsNullOrWhiteSpace($VMHost))
        
        # Select Datastore
        Write-Host "`nAvailable Datastores:"
        Get-Datastore -ErrorAction Stop | Format-Table -AutoSize
        do {
            $datastore = Read-Host -Prompt "Select your datastore"
            if ([string]::IsNullOrWhiteSpace($datastore)) {
                Write-Host "Datastore cannot be empty. Please try again." -ForegroundColor Red
            }
        } while ([string]::IsNullOrWhiteSpace($datastore))
        
        # Set new VM name
        do {
            $newName = Read-Host -Prompt "Set the new VM name"
            if ([string]::IsNullOrWhiteSpace($newName)) {
                Write-Host "VM name cannot be empty. Please try again." -ForegroundColor Red
            }
        } while ([string]::IsNullOrWhiteSpace($newName))

        # Build json
        $configJson = @"
{
    "current": {
        "vserver": "$vserver",
        "srcVM": "$srcVM",
        "snapshot": "$snapshot",
        "dc": "$dc",
        "VMHost": "$VMHost",
        "datastore": "$datastore",
        "newVMName": "$newName"
    }
}
"@

        # Write to Desktop
        $desktopPath = [Environment]::GetFolderPath("Desktop")
        $configPath = Join-Path $desktopPath "config.json"
        $configJson | Out-File -FilePath $configPath -Encoding UTF8

        Write-Host "Successfully updated config.json at: $configPath" -ForegroundColor Green
    }
    catch {
        Write-Error "Failed in New-VMFromSnapshot: $_"
        throw
    }
}

function Invoke-VMClone {
    <#
    .SYNOPSIS
        Clones a VM from a snapshot using linked clone method
    
    .DESCRIPTION
        Creates a linked clone from a snapshot, then creates a full clone, 
        takes a new base snapshot, and removes the linked clone
    
    .PARAMETER ConfigPath
        Path to config.json file (default: Desktop\config.json)
    
    .EXAMPLE
        Invoke-VMClone
        Invoke-VMClone -ConfigPath "C:\path\to\config.json"
    #>
    
    [CmdletBinding()]
    param(
        [Parameter()]
        [string]$ConfigPath = (Join-Path ([Environment]::GetFolderPath("Desktop")) "config.json")
    )
    
    try {
        # Check if config exists
        if (-not (Test-Path $ConfigPath)) {
            throw "Config file not found at: $ConfigPath. Please run New-VMFromSnapshot first."
        }
        
        # Read config
        Write-Host "Reading config from: $ConfigPath"
        $config = Get-Content $ConfigPath -Raw | ConvertFrom-Json
        
        # Validate config has required fields
        if ([string]::IsNullOrWhiteSpace($config.current.srcVM)) {
            throw "Source VM not found in config. Please run New-VMFromSnapshot first."
        }
        
        # Get VM objects
        Write-Host "Getting VM: $($config.current.srcVM)"
        $vm = Get-VM -Name $config.current.srcVM -ErrorAction Stop
        
        Write-Host "Getting snapshot: $($config.current.snapshot)"
        $snapshot = Get-Snapshot -VM $vm -Name $config.current.snapshot -ErrorAction Stop
        
        Write-Host "Getting VM Host: $($config.current.VMHost)"
        $vmhost = Get-VMHost -Name $config.current.VMHost -ErrorAction Stop
        
        Write-Host "Getting Datastore: $($config.current.datastore)"
        $ds = Get-Datastore -Name $config.current.datastore -ErrorAction Stop
        
        # Create linked clone
        $linkedClone = "{0}.linked" -f $vm.name
        Write-Host "Creating linked clone: $linkedClone"
        $linkedvm = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
        
        # Create full clone
        Write-Host "Creating full clone: $($config.current.newVMName)"
        $newvm = New-VM -Name $config.current.newVMName -VM $linkedvm -VMHost $vmhost -Datastore $ds
        
        # Create base snapshot
        Write-Host "Creating base snapshot"
        $newvm | New-Snapshot -Name "Base"
        
        # Remove linked clone
        Write-Host "Removing linked clone"
        $linkedvm | Remove-VM -Confirm:$false
        
        Write-Host "Successfully cloned VM: $($config.current.newVMName)" -ForegroundColor Green
    }
    catch {
        Write-Error "Failed in Invoke-VMClone: $_"
        throw
    }
}
```

<p> Now we need to create 4 more functions. New-Network which will create a new virtual switch and new port group on the configured VMHost (vcenter), Get-Network which will return the network and mac address of a system, Start-VMinteractive, Stop-VMinteractive, and Set-Network which will assign a network to a system's VM settings.</p>

```
function New-Network {
    try {
        # Show available VMHosts and select one
        Write-Host "`nAvailable VMHosts:" -ForegroundColor Cyan
        Get-VMHost -ErrorAction Stop | Format-Table -AutoSize

        do {
            $vmHostName = Read-Host -Prompt "Enter the VMHost name to create the virtual switch on"
            if ([string]::IsNullOrWhiteSpace($vmHostName)) {
                Write-Host "VMHost name cannot be empty. Please try again." -ForegroundColor Red
            }
        } while ([string]::IsNullOrWhiteSpace($vmHostName))

        # Required: Virtual Switch Name
        do {
            $vSwitchName = Read-Host -Prompt "Enter a name for the new virtual switch"
            if ([string]::IsNullOrWhiteSpace($vSwitchName)) {
                Write-Host "Virtual switch name cannot be empty. Please try again." -ForegroundColor Red
            }
        } while ([string]::IsNullOrWhiteSpace($vSwitchName))

        # Create the virtual switch
        New-VirtualSwitch -VMHost $vmHostName -Name $vSwitchName -ErrorAction Stop
        Write-Host "`nVirtual switch '$vSwitchName' created successfully." -ForegroundColor Green

        # Show available virtual switches on the host
        Write-Host "`nAvailable Virtual Switches on host '$vmHostName':" -ForegroundColor Cyan
        Get-VirtualSwitch -VMHost $vmHostName -ErrorAction Stop | Format-Table -AutoSize

        do {
            $selectedSwitch = Read-Host -Prompt "Enter the virtual switch name to create a port group on"
            if ([string]::IsNullOrWhiteSpace($selectedSwitch)) {
                Write-Host "Virtual switch name cannot be empty. Please try again." -ForegroundColor Red
            }
        } while ([string]::IsNullOrWhiteSpace($selectedSwitch))

        # Required: Port Group Name
        do {
            $pgName = Read-Host -Prompt "Enter a name for the new port group"
            if ([string]::IsNullOrWhiteSpace($pgName)) {
                Write-Host "Port group name cannot be empty. Please try again." -ForegroundColor Red
            }
        } while ([string]::IsNullOrWhiteSpace($pgName))

        # Create the port group — VirtualSwitch requires an object
        $virtualSwitch = Get-VirtualSwitch -VMHost $vmHostName -Name $selectedSwitch -ErrorAction Stop
        New-VirtualPortGroup -Name $pgName -VirtualSwitch $virtualSwitch -ErrorAction Stop
        Write-Host "`nPort group '$pgName' created successfully on switch '$selectedSwitch'." -ForegroundColor Green

    }
    catch {
        Write-Error "Failed in New-Network: $_"
        throw
    }
}

function Get-Network {
    try {
        # Show available VMs
        Write-Host "`nAvailable VMs:" -ForegroundColor Cyan
        Get-VM -ErrorAction Stop | Format-Table -AutoSize

        do {
            $vmName = Read-Host -Prompt "Enter the VM name to get network info on"
            if ([string]::IsNullOrWhiteSpace($vmName)) {
                Write-Host "VM name cannot be empty. Please try again." -ForegroundColor Red
            }
        } while ([string]::IsNullOrWhiteSpace($vmName))

        # Get network adapters — accepts string
        Write-Host "`nNetwork Adapters for '$vmName':" -ForegroundColor Cyan
        Get-NetworkAdapter -VM $vmName -ErrorAction Stop | Format-Table -AutoSize

        # Get IP — requires VM object for .Guest.IPAddress
        $vm = Get-VM -Name $vmName -ErrorAction Stop
        $ipAddress = $vm.Guest.IPAddress[0]
        Write-Host "`nPrimary IP Address: $ipAddress" -ForegroundColor Green

    }
    catch {
        Write-Error "Failed in Get-Network: $_"
        throw
    }
}

function Start-VMInteractive {
    try {
        # Get all powered off VMs
        $poweredOffVMs = Get-VM -ErrorAction Stop | Where-Object { $_.PowerState -eq "PoweredOff" }

        if ($poweredOffVMs.Count -eq 0) {
            Write-Host "No powered off VMs found." -ForegroundColor Yellow
            return
        }

        Write-Host "`nPowered Off VMs:" -ForegroundColor Cyan
        $poweredOffVMs | Format-Table -Property Name, PowerState -AutoSize

        do {
            $selection = Read-Host "Enter the name of the VM you want to start"
            if ([string]::IsNullOrWhiteSpace($selection)) {
                Write-Host "VM name cannot be empty. Please try again." -ForegroundColor Red
            }
        } while ([string]::IsNullOrWhiteSpace($selection))

        Start-VM -VM $selection -Confirm:$false -ErrorAction Stop
        Write-Host "$selection started successfully." -ForegroundColor Green
    }
    catch {
        Write-Error "Failed in Start-VMInteractive: $_"
        throw
    }
}

function Stop-VMInteractive {
    try {
        # Get all powered on VMs
        $poweredOnVMs = Get-VM -ErrorAction Stop | Where-Object { $_.PowerState -eq "PoweredOn" }

        if ($poweredOnVMs.Count -eq 0) {
            Write-Host "No powered on VMs found." -ForegroundColor Yellow
            return
        }

        Write-Host "`nPowered On VMs:" -ForegroundColor Cyan
        $poweredOnVMs | Format-Table -Property Name, PowerState -AutoSize

        do {
            $selection = Read-Host "Enter the name of the VM you want to stop"
            if ([string]::IsNullOrWhiteSpace($selection)) {
                Write-Host "VM name cannot be empty. Please try again." -ForegroundColor Red
            }
        } while ([string]::IsNullOrWhiteSpace($selection))

        Stop-VM -VM $selection -Confirm:$false -ErrorAction Stop
        Write-Host "$selection stopped successfully." -ForegroundColor Green
    }
    catch {
        Write-Error "Failed in Stop-VMInteractive: $_"
        throw
    }
}

function Set-Network {
    try {
        # Show available VMs
        Write-Host "`nAvailable VMs:" -ForegroundColor Cyan
        Get-VM -ErrorAction Stop | Format-Table -AutoSize

        do {
            $vmName = Read-Host -Prompt "Enter the VM name to configure the network adapter on"
            if ([string]::IsNullOrWhiteSpace($vmName)) {
                Write-Host "VM name cannot be empty. Please try again." -ForegroundColor Red
            }
        } while ([string]::IsNullOrWhiteSpace($vmName))

        # Show available network adapters — accepts string
        Write-Host "`nAvailable Network Adapters for '$vmName':" -ForegroundColor Cyan
        Get-NetworkAdapter -VM $vmName -ErrorAction Stop | Format-Table -AutoSize

        do {
            $adapterName = Read-Host -Prompt "Enter the network adapter name to configure"
            if ([string]::IsNullOrWhiteSpace($adapterName)) {
                Write-Host "Adapter name cannot be empty. Please try again." -ForegroundColor Red
            }
        } while ([string]::IsNullOrWhiteSpace($adapterName))

        # Show available virtual networks
        Write-Host "`nAvailable Virtual Networks:" -ForegroundColor Cyan
        Get-VirtualNetwork -ErrorAction Stop | Format-Table -AutoSize

        do {
            $networkName = Read-Host -Prompt "Enter the virtual network name to assign to the adapter"
            if ([string]::IsNullOrWhiteSpace($networkName)) {
                Write-Host "Network name cannot be empty. Please try again." -ForegroundColor Red
            }
        } while ([string]::IsNullOrWhiteSpace($networkName))

        # Set-NetworkAdapter requires adapter object, NetworkName accepts string
        $adapter = Get-NetworkAdapter -VM $vmName -Name $adapterName -ErrorAction Stop
        Set-NetworkAdapter -NetworkAdapter $adapter -NetworkName $networkName -Confirm:$false -ErrorAction Stop
        Write-Host "`nNetwork adapter '$adapterName' successfully assigned to '$networkName'." -ForegroundColor Green

    }
    catch {
        Write-Error "Failed in Set-Network: $_"
        throw
    }
}
```

<html><body>
<!--StartFragment--><html><head></head><body><h1>Configuring SSH for Ansible: VyOS (Client) + Ubuntu (Manager)</h1>
<p>This guide walks through setting up passwordless SSH authentication between an Ubuntu control node and a VyOS managed device, then configuring Ansible to manage VyOS.</p>
<hr>
<h2>Prerequisites</h2>
<ul>
<li>Ubuntu machine with Ansible installed</li>
<li>VyOS device accessible over the network</li>
<li>SSH access to VyOS with a user account and password (for initial setup)</li>
</ul>
<hr>
<h2>1. Generate an SSH Key on Ubuntu</h2>
<p>On your Ubuntu control node, generate an ed25519 key pair:</p>
<pre><code class="language-bash">ssh-keygen -t ed25519 -C "ansible" -f ~/.ssh/ansible_key
</code></pre>
<p>Press Enter twice to skip the passphrase, or set one and use <code>ssh-agent</code>.</p>
<hr>
<h2>2. SCP the Public Key to VyOS</h2>
<p>Copy the public key to the VyOS device. You will need to enter your VyOS password this one time:</p>
<pre><code class="language-bash">scp ~/.ssh/ansible_key.pub &lt;your-user&gt;@&lt;vyos-ip&gt;:/home/&lt;your-user&gt;/ansible_key.pub
</code></pre>
<hr>
<h2>3. Install the Public Key on VyOS</h2>
<p>SSH into VyOS and store the key components as variables. This avoids any need to copy and paste:</p>
<pre><code class="language-bash">KEY_TYPE=ssh-ed25519
KEY_STRING=$(awk '{print $2}' /home/&lt;your-user&gt;/ansible_key.pub)
</code></pre>
<p>Verify the variables are correct:</p>
<pre><code class="language-bash">echo $KEY_TYPE
echo $KEY_STRING
</code></pre>
<p><code>KEY_TYPE</code> should show <code>ssh-ed25519</code> and <code>KEY_STRING</code> should be a long base64 string. Once confirmed, configure the key:</p>
<pre><code class="language-bash">configure
set system login user &lt;your-user&gt; authentication public-keys ansible type $KEY_TYPE
set system login user &lt;your-user&gt; authentication public-keys ansible key $KEY_STRING
commit
save
</code></pre>
<p>Clean up the temporary key file:</p>
<pre><code class="language-bash">rm /home/&lt;your-user&gt;/ansible_key.pub
</code></pre>
<hr>
<h2>4. Test Passwordless SSH from Ubuntu</h2>
<p>Back on your Ubuntu machine, test the connection:</p>
<pre><code class="language-bash">ssh -i ~/.ssh/ansible_key &lt;your-user&gt;@&lt;vyos-ip&gt;
</code></pre>
<p>If you drop into the VyOS shell with no password prompt, the key setup is working. If it still asks for a password, verify the key is registered on VyOS:</p>
<pre><code class="language-bash">show system login user &lt;your-user&gt;
</code></pre>
<hr>
<h2>5. Configure SSH Client on Ubuntu (Optional)</h2>
<p>Create or edit <code>~/.ssh/config</code> to simplify connections:</p>
<pre><code>Host vyos-target
    HostName &lt;vyos-ip&gt;
    User &lt;your-user&gt;
    IdentityFile ~/.ssh/ansible_key
    StrictHostKeyChecking accept-new
</code></pre>
<hr>
<h2>6. Install Ansible Collections</h2>
<p>Install the required collections for managing VyOS:</p>
<pre><code class="language-bash">ansible-galaxy collection install vyos.vyos
ansible-galaxy collection install ansible.netcommon
</code></pre>
<hr>
<h2>7. Create the Ansible Inventory</h2>
<p>Create an inventory file (e.g. <code>hosts.yml</code>):</p>
<pre><code class="language-yaml">all:
  hosts:
    vyos-router:
      ansible_host: &lt;vyos-ip&gt;
      ansible_user: &lt;your-user&gt;
      ansible_ssh_private_key_file: ~/.ssh/ansible_key
      ansible_network_os: vyos.vyos.vyos
      ansible_connection: ansible.netcommon.network_cli
</code></pre>
<blockquote>
<p><strong>Note:</strong> The <code>network_cli</code> connection plugin is required because VyOS doesn't have a standard Linux SSH shell. This plugin handles the VyOS CLI session properly.</p>
</blockquote>
<hr>
<h2>8. Test Ansible Connectivity</h2>
<pre><code class="language-bash">ansible vyos-router -i hosts.yml -m vyos.vyos.vyos_facts
</code></pre>
<p>If this returns device facts, Ansible is fully configured and communicating with your VyOS device.</p>
<hr>
<h2>Troubleshooting</h2>

Issue | Solution
-- | --
Permission denied (publickey) | Verify the key is installed on VyOS with show system login user <your-user>
Network is unreachable | Confirm Ubuntu can ping the VyOS management IP and port 22 is open
Unable to automatically determine host network os | Ensure ansible_network_os is set in your inventory
Slow SSH connections | Disable reverse DNS on VyOS with set service ssh disable-host-validation
loadkey command not found | loadkey has been deprecated in newer VyOS versions — use the manual set system login user ... method described above

</body></html><!--EndFragment-->
</body>
</html>
