# Lab00 - Routing and Windows
*Disclaimer: The following content is taken from the class SYS-265 Administered by Champlain College*

Prerequisites: SYS-255

### Before starting take a snapshot of every single VM!

This lab will rely on some of the skills you have already learned in Systems Administration 1 and Network Protocols.  You will build a simple network that will serve as the foundation for future labs.  It is important that you make this a reliable build that you have total familiarity with because subsequent activities will use this architecture as a point of departure.

## Requirements

### FW01
Firewall is a pfSense router + firewall + gateway that you will need to configure in order to route traffic between your private network and your public network. As in SYS-255, FW has two network interfaces.  
You will have your unique public IP address assigned via on the Canvas home page.
(My IP for this class is 10.0.17.102)


<img width="930" height="834" alt="demo1" src="https://github.com/user-attachments/assets/0bade991-7725-4c67-8544-f97261b153a9" />



### Virtual Networking
The following screenshot below shows the appropriate virtual network configuration for fw01. 
Notes: (PLEASE MAKE SURE YOU DO THIS, AND THEN SNAPSHOT BEFORE STARTING!)

<img width="623" height="208" alt="demo2" src="https://github.com/user-attachments/assets/92ef7840-9e4e-404b-aebd-f197df395d9a" />


## Default passwords
* Rocky VM:  root/Ch@mpl@1n!25
* Ubuntu VM:  ubuntu/Ch@mpl@1n!25
* pfsense: admin/pfsense


## Steps:

Power on your fw01 VM and Open a VM Console
Find the menu items or icons that allow you to first power on, and then open a web console to your firewall virtual machine.
This is what it will look like below:

<img width="621" height="407" alt="demo3" src="https://github.com/user-attachments/assets/98d2b493-b0f7-4fd7-9e0d-bf3dccc2f526" />


Step 1: Assign Interfaces
Our interfaces should be assigned in the same order as they appeared in our VMWare configuration, namely the WAN should be associated with the first interface and the LAN should be associated with the second interface. 

To double check & match network interface addresses, first find out the MAC addresses of the FW01’s network interfaces:  
### 1. Select 1 to reassign Network Interfaces and follow the following steps:

For due diligence, double check the MAC addresses to match what Proxmox. You can verify by making sure that vtnet0 matches the MAC address of the WAN since that is what we set it as.
2. Do not configure VLANs now
3. The WAN interface name should be changed to vtnet0
4. The LAN interface name should be changed to vtnet1
5. If prompted for an optional interface, just select <ENTER>
If successful, your interfaces should look like this:
When prompted to proceed, do so.
### Step 2: Set interface IP address
The first interface vtnet0 will be assigned to an WAN address that is documented in the course Network Assignments in Canvas. This interface represents the outside of your network.  Make sure to use your assigned IP address instead of the instructor IP address shown in the following screenshots.
1. Select 2 to Set interface IP Address
2. Select 1 again to pick the WAN interface
3. Do not use DHCP for the WAN IPv4 address
You are using a 24 bit subnet mask
4. For the WAN, your upstream gateway is 10.0.17.2
Use the gateway as your IPv4 name server as well
5. We will not be using IPv6, respond no when asked about DHCP.
6. Press <ENTER> to bypass IPv6 configuration
7. When asked about HTTP for the GUI, respond no (we want to use secure https)
### Part Two of setting IPS
1. Select 2 again to configure the other Interface's IP Address
2. Select 2 to pick the LAN interface
3. We are not using DHCP
4. Your LAN IP Address is 10.0.5.2.  This is the same for every student.
5. You are using a 24 bit subnet mask
6. You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
7. No DHCP
8. Press <ENTER> to bypass IPv6 configuration
9. Do not enable a LAN DHCP Server
10. Do not revert to HTTP
If you have followed all the steps correctly it should look similar to this:

<img width="620" height="406" alt="demo4" src="https://github.com/user-attachments/assets/f5d9323a-683e-46eb-b4cb-f0b7918bb914" />

### FW01 done (for now) WKS01 time :)

Figure out how to adjust wks01's VMWare Network Configuration such that it is on your LAN segment (see above for reference 'second picture') 0:

### Your hostname/computer name should be set to wks01-yourfirstname.

1. Open File Explorer
2. Right-click on “This PC”
3. Click “Properties”
4. Click on “Change Settings”
5. Click “Change” next to “To rename this computer…”
6. Then type: wks01-yourfirstname
7. Check “firstname” to your real first name.


The Windows 11 desktop system (wks01) will display the champuser username which uses its default password (in Canvas). You will need to set up a new local administrator account, which you will use for the rest of the term.
Here are [specific instructions](https://docs.google.com/document/d/1mnjUIZ1UqK6Klw2ZKlOs8Gf7nMETFqud6lb-eIyD2HE/edit?usp=sharing) on how to add a new local administrative user.

<img width="476" height="215" alt="d1" src="https://github.com/user-attachments/assets/8e8765c7-4b1e-4d19-bb32-e3f1d212af96" />

Make sure you have the following network configuration items taken care of following installation:

<img width="352" height="405" alt="d2" src="https://github.com/user-attachments/assets/11cedac1-1881-4c2a-bfde-1bbe2fb278bd" />

### fw01 gui configuration
You may have noticed that your Windows 11 system is not connected to the internet, so we will need to adjust our firewall (fw01) to make this happen.  Navigate to fw01's IP LAN IP address (bypass any certificate warning).

Note: If you are not able to access this page then you have an issue that you must go back and check for

The page should look like this:

<img width="590" height="499" alt="d3" src="https://github.com/user-attachments/assets/4cc3cead-79c4-4048-9525-423ef0051682" />

Login information provided above in the beginning of this page

### Go through the setup wizard and make the following changes:
1. System Wizard: General Information
2. Hostname: fw1-yourfirstname
3. Domain: yourfirstname.local
4. Primary DNS: 8.8.8.8
5. System Wizard:  Configure WAN Interface
6. RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
7. System / User Manager:  Set Root Password (Up to you. If you set it, then you need to remember it!)

Should look like this:

<img width="825" height="605" alt="e2" src="https://github.com/user-attachments/assets/4303bc31-8a43-4266-9a4e-e195b427bc5e" />

### You should now have internet access!

From here on out I did not include as many notes because I want to be able to remember the process. I still included notes for reference because I am human and can forget things. Important notes: 

## AD01 - Server Core

1. Change and record the new administrator password for the Server Core machine.
2. Using sconfig, configure the following:

Network Settings

	* IP:  10.0.5.5

	* Netmask: 255.255.255.0

	* Gateway: 10.0.5.2

	* Preferred DNS: 10.0.5.2

3. Computer Name:  ad01-yourname (for me ad01-seb)

### Installing AD on Server Core.

In previous courses, you have relied on the GUI to install AD.  This time, we will use powershell.

On AD01, invoke Powershell and use the CLI to install Active Directory and create a new Forest with a Domain Name of yourfirstname.local (not hermione.local…)

Read through the install prompts, and it will take some moments & of course an auto reboot.

## Configure MGMT01

MGMT01 is a Server 2019 with GUI.  Its job will be to remotely manage any server core systems.  It should be configured with Network Adapter 1 on SYS265-LAN-your.name just like the other LAN based VMs.

1. Using sconfig from command prompt, make updates manual
2. MGMT01 should have the IP address of 10.0.5.10
3. gateway of 10.0.5.2
4. DNS should be set to the IP of the new DNS server
5. Hostname should be mgmt01-firstname
6. Join it to your domain

After rebooting mgmt01, make sure you login to the domain, and not the local host.

On MGMT01, figure out how to Install the following features on mgmt01:

<img width="384" height="294" alt="de22" src="https://github.com/user-attachments/assets/74c0a0a7-d65b-4f0f-9049-536465d6c2f1" />

Using Server Manager on mgmt01, add ad01 to the list of managed servers.

### Domain Users

* Using Active Directory Users and Computers, create the following domain named users:
* first.lastname (domain named user)
* first.lastname-adm (domain named admin)
* Add your -adm account to the Domain Admins group

### DNS

* Create a Reverse Lookup Zone for the 10.0.5 network
* Create an A record and PTR record for fw01-yourname
* Manually add the PTR records for ad01 and mgmt01. Your PTR records should look similar to this: (I just used this one as an example)

<img width="611" height="206" alt="adds" src="https://github.com/user-attachments/assets/9a47d590-a411-4e3e-ba79-4b0d968ee629" />


On MGMT01, logout and then re-login as your -adm@yourdomain account

### Notes: I accidentally skipped this step which gave me issues because I was not a domain admin. I made another domain admin account to fix this, and once I realized that I wasn't logged in with the original one I felt so silly. Please make sure you are running correct commands/steps on correct accounts.

Once all of this is done have WKS01 join the domain

## Deliverables:

Deliverable 1: Invoke powershell on mgmt01 and query the active directory for your three Windows computers:

<img width="495" height="593" alt="sub1" src="https://github.com/user-attachments/assets/0bcb2c72-efe8-4d68-b31a-d02ccdc0816f" />

Deliverable 2: Enumerate your two named Domain Users (adjust filter for your name)

<img width="620" height="365" alt="sub2" src="https://github.com/user-attachments/assets/117510ba-5209-4e9c-8c2d-3e75f883f2ab" />


Deliverable 3: Print your DNS Server address and DNS A Records


<img width="1472" height="704" alt="dot1" src="https://github.com/user-attachments/assets/cea6487e-5532-4924-978b-b87171f3b811" />


Deliverable 4: Check the first 3 hops of your route.  Your network route should go through fw01's LAN interface(10.0.5.2) to the WAN default gateway 10.0.17.2 and then out through the CYBER.LOCAL default gateway on the 192.168.4.0/24 Network.  You can use the powershell or the traditional tracert method.  Provide a screenshot.

<img width="594" height="344" alt="sub4" src="https://github.com/user-attachments/assets/9b8f03a6-e7c9-4c7c-ab64-4eaef3837fab" />


Deliverable 5: Deliverable 3 asked for A records.  Figure out how to enumerate all the PTR records.  Provide the command and the output PTR records.  Here's what the output should look like:

<img width="624" height="162" alt="sub5" src="https://github.com/user-attachments/assets/3b61a49b-9405-4f52-bf57-243372f83701" />



# TroubleShooting Steps:

1. Make sure you had the correct Syntax
2. Ensure you make sure your IPs are all set correctly
3. Ensure you are on the correct account (Admin/Domain Admin)
4. If all three previous steps are correctly then make sure you know how to navigate to desginated area (use google if you need help)
5. check all previous steps to ensure they are correct
6. If you are locked out or did something you can't undo, then revert to your snapshot :(