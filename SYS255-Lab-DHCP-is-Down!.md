commands used on FS


`dism.exe /Online /enable-feature /featurename:DHCPServer`

type `powershell` on the same terminal

`DhcpServerv4Scope -Name "Internal" -StartRange 10.0.5.150 -EndRange 10.0.5.200 -SubnetMask 255.255.255.0 -Description "Internal Network`

`Set-DhcpServerv4OptionValue -DNSServer 10.0.5.6 -DNSDomain cameron.local -Router 10.0.5.2`

`Add-DhcpServerInDC -DNSName cameron.local`
