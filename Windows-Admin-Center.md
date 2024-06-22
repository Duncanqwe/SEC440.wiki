## AD01 Setup
### Initial Start
* Make sure it on the LAN network
* Power on and change the password

### Change timezone and set hostname
* Set updates to manual (option 5)
* Set the timezone to EST (option 9)
* Set the hostname to AD01-ethan (option 2)
* Restart

### Configure Network
* Open network settings in sconfig (option 8)
* Configure IPv4 settings:
* IP: 10.0.5.5
* Subnet: 255.255.255.0
* Gateway: 10.0.5.1
* DNS: 10.0.5.1

* Quick Test
> * Ping google
```
ping google.com
```

### Install AD DS and Set Domain Name:
```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "ethan.local"
```
* Restart the VM

### Install DNS and Create Zones:
```
Install-WindowsFeature DNS -IncludeManagementTools
Add-DnsServerPrimaryZone -NetworkID 10.0.5.0/24 -ReplicationScope "Domain"
Add-DnsServerResourceRecordA -CreatePtr -Name "fs01-ethan" -ZoneName "ethan.local" -AllowUpdateAny -IPv4Address "10.0.5.7"
Add-DnsServerResourceRecordPtr -Name "5" -ZoneName "5.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "ad01-ethan.ethan.local"
```

### Verify DNS Configuration:
* Run nslookup on the servers:
```
nslookup ad01-ethan
nslookup fs01-ethan
```

### Create Domain Admin User:
* Path `Users and Computers > ethan.local > Users`
* Create a new user named ethan-adm
* Add the user to Domain Admins and Enterprise Admins

### Log in as Domain Admin and Install DHCP:
```
Install-WindowsFeature DHCP -IncludeManagementTools
netsh dhcp add securitygroups
Restart-Service dhcpserver
Add-DHCPServerv4Scope -Name "wac-scope" -StartRange 10.0.5.50 -EndRange 10.0.5.75 -SubnetMask 255.255.255.0 -State Active -LeaseDuration 1.00:00:00
Set-DHCPServerv4OptionValue -ScopeID 10.0.5.0 -DnsDomain ethan.local -DnsServer 10.0.5.5 -Router 10.0.5.1
Add-DHCPServerInDC -DnsName "ad01-ethan.ethan.local" -IpAddress 10.0.5.5
Restart-Service dhcpserver
```

## FS01 Setup
### Initial Start
* Make sure it on the LAN network
* Power on and change the password

### Change timezone and set hostname
* Set updates to manual (option 5)
* Set the timezone to EST (option 9)
* Set the hostname to AD01-ethan (option 2)
* Restart

### Configure Network
* Open network settings in sconfig (option 8).
* IP: 10.0.5.7
* Subnet: 255.255.255.0
* Gateway: 10.0.5.1
* DNS: 10.0.5.5

### Join Domain:
Open PowerShell and join the domain:
```
Add-Computer -DomainName ethan.local -Credential ethan-adm -Restart
```

### Log in as Domain Admin and Verify
* Run the follow in Powershell or CMD
```
whoami
nslookup fs01-ethan
nslookup ad01-ethan
```

## WKS01 Setup
### Initial Start
* Make sure it on the LAN network

### Join the Domain
```
Add-Computer -DomainName ethan.local -NewName wks01-ethan -Credential ethan-adm -Restart
```
Note: If you encounter an error with renaming the PC, use the following command:
```
Rename-Computer -NewName wks01-ethan -DomainCredential ethan.local\ethan-adm -Restart
```

### Firewall ICMP
* `Windows Defender Firewall > Advanced Settings > Inbound Rules > File and Printer Sharing (echo requests IPv4)` Enable Both
* Renew the IP
```
ipconfig /renew
```

## The Lab

On AD01 you will met with this prompt click get more info

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/48c77d63-034d-4681-a3fe-74951e2a541a)

After running the download wizard you are given your URL for WAC

> Since we are using a domain add ethan.local after `https://fs01.ethan.local`

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/7015306c-5ec7-4084-8cc3-f68d71ef9741)

Sign in with your Domain Admin credentials

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/7d87e75e-e44d-4e1f-9438-03825317ee47)

You will be met with this home screen

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/9fcfd45b-a394-49e7-ab07-24acad028cce)

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/f53193e6-5be1-428c-ac44-2d8a3d1292d4)

Add WKS01 and AD01 then click on AD01 you will enter your Domain Admin credentials 

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/04b146ec-31d4-4f91-bc8e-b66d7112ead8)

Click the cog at the top right > click extensions > add Active Directory and DNS

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/98a2f823-c2a5-4196-b689-e14ea7cdff80)
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/6dc84285-e3a1-48bf-99b0-83c7b62e6814)
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/3fa705f9-adf1-4416-b5d6-d2cd2d79f70f)

You should now be able to also launch a PowerShell session 

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/8f4c69f9-c115-406e-99fc-769ad567a387)

Create a new folder then move wks01 from Computers to the new folder you created

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/26fda03d-8f67-4b07-b543-324accb7b15d)

After that go in to Group Policy Management > Domains > ethan.local, Find the folder you just created, Right click and select "Create a GPO in this Domain, and link it here", Naming it WAC

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/6307edfd-bfe2-44c5-8850-ebfae806085f)
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/274073b4-3951-4531-89cf-6871732b96eb)

WAC > Edit, go to Computer Configuration > Policies > Administrative Templates > Windows Components > Windows Remote Management (WinRM) > WinRM Service. Select Enabled and `*` both IPv4&6 filter

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/baae191e-05eb-4763-a6c5-9df8f13d8536)

Next go to Computer Configuration > Policies > Windows Settings > Security Settings > System Services. Check Define this policy setting and select Automatic 

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/13d903d0-77cc-4688-ba7e-618193395cdd)

Next go to Computer Configuration->Policies->Windows Settings->Security Settings->Windows Defender Firewall->Windows Defender Firewall. Right click Inbound Rules and create a new rule

Type: Predefined: Windows Remote Management

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/b4cb4eb9-110b-4e51-a433-59cecb03b957)

Predefined Rules: unselect the first rule (public)

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/4c863eaa-c23c-42b1-8ca5-5cab52179013)

Action: Allow the connection

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/249295cd-2a63-4917-9c4a-fa3eb02256e0)

After Making these changes go onto wks01 and run `gpupdate` then restart it 

Once wks01 is restarted go back to WAC click on WKS01 put in your credentials was a caviot to the username `ETHAN\ethan-adm`. Then click the cog and enable Remote Desktop.

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/7541388d-8be2-4242-838e-982ca5a13262)

Sign in again and you will have access

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/7938184f-c076-411d-a1ae-67306ea1db78)

