
```markdown
# DFS on Server Manager for Windows

## Introduction

This guide provides instructions on how to use DFS on Server Manager for Windows. 


## Basic Commands

`sconfig` is like `nmtui` but for Windows.

## Troubleshooting

If you encounter issues when adding a server to Windows Server Manager, such as a Kerberos authentication error, try removing and re-adding the machine. Also, try adding through Active Directory over DNS.

## DFS Remote Locations

Remember to keep note of the remote location of the file shared server. Usually, it's in the format `\\servername\folder`.

- DFS01 remote location: `\\dfs01-cameron\dfs1`
- DFS02 remote location: `\\dfs02-cameron\dfs2`

## Firewall Configuration

To enable file sharing, open the firewall with the following command:


netsh advfirewall firewall set rule group="Remote File Server Resource Manager Management" new enable=yes
```

## Important Note

When adding groups and setting permissions for who can do what on the file share, remember to click EVERY apply button that is there. Or it won't save and you will get an access denied issue.

## Adding DFS Management Tools Feature

Go to add roles and features on the computer you want this time MGMT. Then go to features, expand Remote Server Administration Tools, Role Administration Tools, and then expand File Services Tools. Select DFS Management Tools.

There are also other features that you can use like namespace and replication which rely on DFS management.

## Creating a New DFS Namespace

Create a new DFS Namespace on MGMT01, making it a namespace server. Name the namespace "dfsshare", editing the share permissions to allow all users read & write to a local path of `C:\DFSRoots\dfshare` for a domain-based namespace.

When editing permissions, you need to click edit settings in namespace and name settings.


![image](https://github.com/CameronJalbert/Cameron-Tech-Journal/assets/113962445/c6075c69-b0a6-475e-b37f-53f5071a9992)


Then click okay after that and then go to server name spaces to see if it's actually there then go back to namespaces and create a new folder.

![image](https://github.com/CameronJalbert/Cameron-Tech-Journal/assets/113962445/d8e3c01b-d60f-4104-8ffe-3c7b03b0ab0d)
![image](https://github.com/CameronJalbert/Cameron-Tech-Journal/assets/113962445/41413397-72c9-48bd-83b5-fac7f5b2f79d)
![image](https://github.com/CameronJalbert/Cameron-Tech-Journal/assets/113962445/5c3d70fc-a826-4353-a828-2ab03856397f)


## Replication

![image](https://github.com/CameronJalbert/Cameron-Tech-Journal/assets/113962445/4be2b066-e61d-4064-8412-6c1e80955a53)


The text above is really useful. "If the folders to be replicated already exist on multiple servers, the folders and files on the primary member will be authoritative during initial replication."



## Commands Used

Here's how to manually setup and ADJoin windows computer through PowerShell.

```shell
# This sets the IP. The InterfaceAlias is the name of your network adapter. Some computers have multiple just use ipconfig to find out
# Prefix length is subnet CIDR
New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress "NewIPAddress" -PrefixLength 24 -DefaultGateway "GatewayIP"

# This adds PC to domain and asks for a domain account for login
Add-Computer -DomainName "YourDomainName" -Credential (Get-Credential)

Rename-Computer -NewName "NewHostname" -Restart
```
```
