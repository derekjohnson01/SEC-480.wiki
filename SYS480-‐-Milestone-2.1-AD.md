## Configure the VM and install the OS

<p>Upload the ISO to the datastore.</p>

<img width="1022" height="499" alt="{87647103-48B4-4629-B423-D1B946046810}" src="https://github.com/user-attachments/assets/928311bd-d43c-4745-a062-19a1629edbdc" />

<p>VM settings.</p>

<img width="793" height="606" alt="{B72371B5-D2B8-490B-8651-3AB6C0FACACC}" src="https://github.com/user-attachments/assets/ced5f91e-d440-4b62-bd4e-376ebc09fbb4" />

<p>Choose install windows using english for language and keyboard load out. Select to install a new version of Windows server.</P>

<p>On the screen where you are prompted to set an admin password, use CTRL+SHIFT+F3 to enter audit mode.</p>

<img width="857" height="701" alt="{C86F6415-8F67-4296-BA9C-831BD5428860}" src="https://github.com/user-attachments/assets/31587211-15ab-444f-85df-d160c1925990" />

<p>Wait for updates to finish and then reboot. It may take multiple checks to find all updates.</p>

<img width="929" height="508" alt="{F1CC2E6C-6A4F-45BF-A110-3FB80D089EBB}" src="https://github.com/user-attachments/assets/afe825d5-4b12-4e64-b7ee-2672342b2447" />

<p>Reboot as many times as needed to finish all updates.</p>

<p>Run the commands from https://tinyurl.com/480sysprep.</p>

<p>Next install VM ware tools under actions --> Guest OS --> install vmware tools --> in the host open file explorer --> navigate to vm ware tools --> run setup.exe.</p>

<img width="1033" height="848" alt="{A963A9C3-0DE1-4E21-A3D1-3883D045BA5E}" src="https://github.com/user-attachments/assets/d419c6a5-7abc-4bc4-a484-1823d58a6da5" />

<p>Take snapshot for the base VM.</p>

<p>Network settings.</p>

<img width="472" height="170" alt="{51F8EA16-AE1B-4753-A9F2-C85527A93D81}" src="https://github.com/user-attachments/assets/149c2e90-416d-4b15-951f-64b138db92e3" />

<p>Powershell command to rename host.</p>

```
Rename-Computer -NewName "your new name"
```








