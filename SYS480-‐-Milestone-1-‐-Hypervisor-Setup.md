## SYS480 - Milestone 1 - Hypervisor Setup

### Install

<p>Turn on your server and navigate to the assigned IP. Then navigate to the iKVM tab under remote connection.</p>

<img width="643" height="386" alt="{7EA91B54-5AC2-4B06-80BC-4C39153AE1E3}" src="https://github.com/user-attachments/assets/98fffe63-b0be-4315-bca9-52f7ddddcf33" />

<p>Log in with your assigned username and password.</p>

<img width="195" height="178" alt="{C5FB655A-A88F-4B31-8FED-730F5AD599C8}" src="https://github.com/user-attachments/assets/c0500ed8-fe8d-4558-b0d1-9be92bdcb427" />

<p>Initiate in power reset in the top right and hit F11 to get to the boot menu. Select your flash drive as the boot media.</p>

<img width="1292" height="864" alt="{9A8CC128-E0F0-4628-9F21-E9E57AD991C1}" src="https://github.com/user-attachments/assets/e562f249-b977-4299-976d-be6506507886" />

<p>Accept the eula then choose the drive with the less amount of space. An * means we need to overwrite what is already there. Arrow down to reset the drive and click space to select the option before hitting enter.</p>

<img width="1025" height="770" alt="{385765C2-F5E2-4D83-B4C4-D510E5F35B52}" src="https://github.com/user-attachments/assets/da7925c9-5e2a-4609-b923-e57793526425" />

<p>Set your root password when prompted and then click f11 to confirm the installation.</p>

<img width="1026" height="680" alt="{EDBF961F-1C07-4BD6-B495-2CA6ED4F41C2}" src="https://github.com/user-attachments/assets/3c4ba637-68e1-47ee-acd8-2833dda425e2" />

## Configure supermicro networking

<p>Select IPv4 configuration and set the ip that is assigned in the google sheet and the default gateway.</P>

<img width="799" height="600" alt="{E07D5EB2-66CE-4799-B70C-0254F664842D}" src="https://github.com/user-attachments/assets/a1829b59-b6c8-4ff9-986c-5de3b1b6eab0" />

## Configure within vmware vcenter

<P>My supermicro server second drive is not showing in vmware vcenter so I will not be making a second datastore.</p>

<p>To configure networking we need to first create a virtual switch named 480-WAN this will be used by the 480-WAN port group.</P>

<img width="798" height="355" alt="{983BD3CD-7634-4690-82D1-2B2FF39D09DC}" src="https://github.com/user-attachments/assets/7f8eef57-e68a-4835-b223-8586ec10542a" />

<p>Next, we want to create a port group named 480-WAN and attach the 480-WAN virtual switch.

<img width="480" height="303" alt="{8BA9B09A-0EA2-4DC6-BB0B-14EE87A09844}" src="https://github.com/user-attachments/assets/87faf04f-0a69-4790-a20f-fc5242905eea" />

## Vyos config

## Configure ubuntu

<p>wget the following url</P>

https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh

<p>VM settings for base xubuntu</P>

<img width="799" height="609" alt="{00DE1D36-D72A-43E7-8CBE-CE96B7F1F0A0}" src="https://github.com/user-attachments/assets/41572eef-6aed-4718-b64a-e544e35ec568" />

<p>Take a base screenshot.</p>

<p>Next, configure your network interface.</p>

<img width="594" height="540" alt="{5752BF2B-940E-49EA-B41D-CC290E7A58ED}" src="https://github.com/user-attachments/assets/e5d6f773-d731-4628-9c37-5ffcd44d9b8c" />

<p>To restart networking on the new xubuntu.</P>

```
sudo systemctl restart systemd-networkd
```

## Install chrome remote desktop


