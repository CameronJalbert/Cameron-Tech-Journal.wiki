# Week 4 PowerCLI, Linked Clones

<img width="619" height="329" alt="image" src="https://github.com/user-attachments/assets/da9537dc-08e0-432c-8121-6270158376be" />

* Install needed packages

<img width="609" height="307" alt="image" src="https://github.com/user-attachments/assets/829ad71d-c213-4992-8d49-b400d85652c0" />

* More pre-Prep

<img width="629" height="305" alt="image" src="https://github.com/user-attachments/assets/424ab924-70b9-4e6d-808c-4fc3c7c4b3dd" />

* Before following through you may want to update everything first. 

<img width="618" height="213" alt="image" src="https://github.com/user-attachments/assets/dd191eea-fdef-407b-ba5b-6f4ac8e0589a" />

* Ansible Version 



<img width="623" height="123" alt="image" src="https://github.com/user-attachments/assets/febf35e4-08d5-4349-abe4-dd71cee131dc" />

* Disable Key Checking

<img width="619" height="99" alt="image" src="https://github.com/user-attachments/assets/126ba1db-be54-443e-8912-659a716baa29" />

* Type "PWSH" to activate powercli, Checking version in the above line 

<img width="616" height="133" alt="image" src="https://github.com/user-attachments/assets/70237b27-4f0f-4e1b-8a8d-f3831365edcc" />

* Install VMware Module 

<img width="626" height="139" alt="image" src="https://github.com/user-attachments/assets/817bb6dd-781b-4281-923a-c2033a952fde" />
<img width="623" height="149" alt="image" src="https://github.com/user-attachments/assets/8c8c38c0-53f9-42c4-8d31-41913816d760" />

* Updating Config

<img width="464" height="42" alt="image" src="https://github.com/user-attachments/assets/22c13531-bcd0-4801-8fa5-a327b5199a59" />

* Installation of Remmina 

<img width="511" height="279" alt="image" src="https://github.com/user-attachments/assets/4bf0d4d9-c8c1-4b1a-99a8-5823f8a70f5d" />


* connect to vCenter 

<img width="512" height="232" alt="image" src="https://github.com/user-attachments/assets/7b051c47-dcaa-4fa8-b12a-329aa63489ea" />

*  Show all VM's

<img width="563" height="259" alt="image" src="https://github.com/user-attachments/assets/7fa6fad4-3dee-4d21-8a9b-7aee87aa90b0" />


* Making Function to tie a specific VM

<img width="631" height="258" alt="image" src="https://github.com/user-attachments/assets/13f08321-9b87-4d22-9fd5-8b70e37dd8c5" />

* Functions made to set variables for our first temporary linked clone 

* The following is the script used to make base VM's ( With the help of Louis Mattiolo) 

``` 
# exampel .\clone.ps1 -SourceVM "server.2019.base" -Snapshot "Base" -NewVMName "server.2019.v2"
# usage: .\clone.ps1 [-SourceVM <name>] [-Snapshot <name>] [-NewVMName <name>] [-vServer <host>] [-VMHost <host>] [-Datastore <name>] [-NewSnapshot <name>]

# params to take in change if needed 
# source vm snapshot and newvm left blank so you can specify in command 
param(
    [string]$vServer     = "vcenter.cam.local",
    [string]$SourceVM    = "",
    [string]$Snapshot    = "",
    [string]$VMHost      = "192.168.3.85",
    [string]$Datastore   = "datastore1",
    [string]$NewVMName   = "",
    [string]$NewSnapshot = "Base"
)

# require these before doing anything prompts if not  
if (-not $SourceVM)  { $SourceVM  = Read-Host "Source VM name" }
if (-not $Snapshot)  { $Snapshot  = Read-Host "Snapshot name" }
if (-not $NewVMName) { $NewVMName = Read-Host "New VM name" }

# gathers objects 
Connect-VIServer $vServer -Credential (Get-Credential)
$vm       = Get-VM -Name $SourceVM
$snap     = Get-Snapshot -VM $vm -Name $Snapshot
$vmhost   = Get-VMHost -Name $VMHost
$ds       = Get-Datastore -Name $Datastore
$linkName = "$($vm.Name).linked"

# creates new linked clone then builds full vm then removes the linked one

Write-Host "Creating linked clone: $linkName"
$linkedVM = New-VM -LinkedClone -Name $linkName -VM $vm -ReferenceSnapshot $snap -VMHost $vmhost -Datastore $ds
Write-Host "Creating full VM: $NewVMName"
$newVM = New-VM -Name $NewVMName -VM $linkedVM -VMHost $vmhost -Datastore $ds
Write-Host "Snapshotting: $NewSnapshot"
$newVM | New-Snapshot -Name $NewSnapshot
Write-Host "Cleaning up linked clone"
$linkedVM | Remove-VM -Confirm:$false
Write-Host "Done. VM '$NewVMName' is ready."
```


<img width="610" height="309" alt="image" src="https://github.com/user-attachments/assets/271e7231-65b0-4b48-8409-5f65bb30dcc6" />

* Ubuntu server setup 

<img width="617" height="404" alt="image" src="https://github.com/user-attachments/assets/f7bb514d-152e-47a8-a9c7-c81a8c1ac3ec" />

* Ubuntu Sysprep 

<img width="267" height="139" alt="image" src="https://github.com/user-attachments/assets/691be25a-ae69-42d3-a67d-b718578ae347" />

* Final result of Base VM'S 

<img width="613" height="360" alt="image" src="https://github.com/user-attachments/assets/11267ee2-30fe-4832-b190-227f3827f7c5" />

* An image with a linked VM being connected via DHCP 
 

