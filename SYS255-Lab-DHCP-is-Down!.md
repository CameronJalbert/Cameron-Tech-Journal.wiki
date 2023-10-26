commands used on FS


`dism.exe /Online /enable-feature /featurename:DHCPServer`

type `powershell` on the same terminal

`DhcpServerv4Scope -Name "Internal" -StartRange 10.0.5.150 -EndRange 10.0.5.200 -SubnetMask 255.255.255.0 -Description "Internal Network`

`Set-DhcpServerv4OptionValue -DNSServer 10.0.5.6 -DNSDomain cameron.local -Router 10.0.5.2`

`Add-DhcpServerInDC -DNSName cameron.local`


Begin by accessing your Active Directory (AD) machine. Navigate to the "Manage" section and select "Add Roles and Features." Choose "ad02" as the target, proceed to the "Features" section, and check the boxes for "RSAT" under the dropdown menu. Then, check the "Role Administration Tools" box and, finally, the "DHCP Server Tools" box. Complete the wizard.

Next, open the Server Manager and access the DHCP (Dynamic Host Configuration Protocol) section. To verify that DHCP is installed on "fs01," right-click it, select "Add Roles and Features," and ensure that the "DHCP Server" role is indeed installed. Exit the wizard when you're done.

You might encounter a yellow banner above "fs01" prompting you to perform additional configurations. Simply follow the provided steps to complete this process.




