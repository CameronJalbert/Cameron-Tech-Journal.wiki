
```markdown
# Stuff

## Creating an OU 

Right click domain and click "new" then make your choice.

## File Sharing 

1. Go to server manager and select machine you want to use. For file share it's preferable to put it on another dedicated machine.
2. Go to the computer right click and click add roles and features. Go through the steps and click on the file share one.

Then run the command:


netsh advfirewall firewall set rule group="Remote File Server Resource Manager Management" new enable=yes
```

Then:

1. Go to server manager and then go to file sharing.
2. Select new task and add the computer you want. Use resources to continue further to complete that prompt.

Take note of paths:

- Remote: `\\mgmt01-cameron\mgmt01`
- Local: `C:\Shares\mgmt01`

Finish prompt and then go to the machines that should access it to see if it works.

## Group Policy Management 

1. Install group policy management through add roles and features. It's a feature. Create it with a name of your choice and then right click the gpo and click edit.
2. To add files, go to computer configuration, policies, software settings, software installation. Add the file.

Then run:

```shell
gpupdate /force
```

On the PC you want immediate action on.

## Commands Used

### Creating OU Powershell

```shell
New-ADOrganizationalUnit -Name "Name of choice"  # IF you need to specify the path add this after the name. -Path "OU=Managers,DC=cameron,DC=local" This i dont entirely understand but you dont need all of them. You can just do DC=Firstpart,DC=Secondpart
```

### Moving Computers to OU Powershell

```shell
Get-ADComputer -Identity "WKS01-CAMERON" | Move-ADObject -TargetPath "OU=Software Deploy,DC=cameron,DC=local"
```

Or

```shell
Move-ADObject -Identity "CN=WKS01,OU=Test,DC=Enterprise,DC=Com" -TargetPath "OU=Software Deploy,DC=Enterprise,DC=Com"
```

### Moving a User

```shell
Get-ADUser -Identity "normaluser" | Move-ADObject -TargetPath "OU=Software Deploy,DC=cameron,DC=local"
```

### Removing Protection from OU

If OU is protected from accidental deletion, remove the protection:

```shell
Set-ADOrganizationalUnit -Identity "OU=Software Deploy,DC=Enterprise,DC=Com" -ProtectedFromAccidentalDeletion $False
```

Or

```shell
$ou = "OU=Software Deploy,DC=cameron,DC=local"
Set-ADOrganizationalUnit -Identity $ou -ProtectedFromAccidentalDeletion $false
```
