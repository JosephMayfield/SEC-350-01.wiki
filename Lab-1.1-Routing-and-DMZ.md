# Configuring RW01

1. Secure your champuser default account by changing the password
2. Add a new sudo user called yourname
3. Set your hostname
4. Make sure you have a static ip that matches the one in the IP assignments spreadsheet.

<img width="720" height="603" alt="{760CD74A-CA85-4C02-A266-076BA5762C18}" src="https://github.com/user-attachments/assets/9624a985-b52e-4582-a93c-6e59c9be034c" />

## **Deliverable 1:  Using rw01's web browser, go to champlain.edu.  Take a screenshot that shows your Proxmox console name and your browser window similar to the following screenshot.**

<img width="1272" height="862" alt="{28C1B9C2-5420-48FB-9E61-7E231D43E99C}" src="https://github.com/user-attachments/assets/c7e167e8-ea37-45e8-b0f1-c720b7a7a398" />

# Configuring basic routing on FW01

Set your DMZ and LAN interfaces to the common IP addresses shown in the spreadsheet.  The following example shows Hermione's interface configuration when complete.  Your IPs for DMZ and LAN should be identical to those shown below.  Your WAN IP Address will be individual

`set interfaces ethernet ethX address IPADDRESS/MASK`

<img width="348" height="322" alt="{C4583169-C930-4DE6-BB8F-C2F8461A8E00}" src="https://github.com/user-attachments/assets/8bace8e7-7a5d-4553-9a7f-db133a8b6557" />

## **Deliverable 2.  Successfully ping google.com and provide a screenshot similar to the one below.**

# Configuring WEB01

Web01 is a Rocky Web Server that should be placed on the DMZ Network with the IP Address of 172.16.50.3/29.  Ensure web01’s network adapter is on the SEC350-DMZ Network.

<img width="401" height="205" alt="{B6591063-D1FE-4C2C-9E58-551596A76618}" src="https://github.com/user-attachments/assets/15c69719-7622-49c0-98b6-0329a0327374" />

You should recall how to set an IP address and hostname in Rocky Linux (SYS 255), so this process should be rather familiar.  Remember: the DMZ is a /29, and not a /24.

<img width="600" height="509" alt="{5F5DFCA0-AD1A-448B-8E51-902DD4A17799}" src="https://github.com/user-attachments/assets/fc6046b7-cdf5-465a-a8ed-a6d12fbbb607" />

Add a sudo user called "yourname" (What was Rocky’s power group again?)

* <img width="383" height="19" alt="{C192034E-3420-40C7-B1CC-077250D4F5CD}" src="https://github.com/user-attachments/assets/1885e9bd-47b9-440a-840f-ede0de047ab0" />

* <img width="444" height="20" alt="{BE0A382E-6488-4302-AD2B-D9AA3F970E24}" src="https://github.com/user-attachments/assets/774633b4-58f9-44fd-8759-df529cadce5c" />

Change the hostname to be "web01-yourname".  

<img width="271" height="31" alt="{426259E2-CEDE-480F-B029-EF0C28A7C651}" src="https://github.com/user-attachments/assets/8e6eb1ca-3a93-474e-85c5-3b5013845c2c" />

Make sure to change the password for root and the default password for champuser to something you know and that others do not.

<img width="447" height="99" alt="{3950F6D7-ABA2-43E6-A378-23AC36DEFCF5}" src="https://github.com/user-attachments/assets/185e5f6e-be35-4b98-a0fd-93194619e911" />

You will need to set the IP/Netmask, Gateway, DNS Servers and Automatically connect.  The following shows Hermione's IP address.  Note that the DMZ interface of fw01 is pingable from web01.

<img width="799" height="365" alt="{D2A87628-B948-4437-9BF0-03C985515EC2}" src="https://github.com/user-attachments/assets/3e98bbda-b807-4db1-ad17-f42766a374f2" />

# Configuring FW01for NAT and DNS Forwarding on FW01.

<img width="673" height="215" alt="{72A537BA-1E64-438F-9E67-9847CE6E6639}" src="https://github.com/user-attachments/assets/04f525cb-05b6-4c14-a664-6771b67b436b" />

<img width="442" height="211" alt="{298C553D-7DB3-4C33-A197-571CABE5A5C9}" src="https://github.com/user-attachments/assets/8e468a21-6d2b-4d08-b102-b4fdd0a964c3" />

## **On web01, you should now be able to ping by IP address, but not hostname yet:**

## **Deliverable 3:  Provide a screenshot of a successful ping from web01 to 8.8.8.8 followed by a failed DNS lookup for google.com.**


<img width="507" height="172" alt="{DA3F98EB-83B9-4E2C-B44C-279F507D2249}" src="https://github.com/user-attachments/assets/22f78957-1705-4b2e-bd4d-caa95c63c4af" />

# Configuring fw01 for DNS forwarding

Tell fw1 to forward DNS requests from the DMZ interface.

<img width="720" height="271" alt="{FC04FB73-3E49-4D9B-971D-7105CAD090B7}" src="https://github.com/user-attachments/assets/970d02c9-113d-4bcc-9d0d-6990541975c1" />

You should now be able to ping resolve DNS

## **Deliverable 4:  Submit a successful ping to google.com from web01, and make sure your hostname is correct as well.**

<img width="707" height="210" alt="{997EDCA7-8363-41EB-ABCC-E0753B609D5C}" src="https://github.com/user-attachments/assets/6c8d9e21-89f0-4e68-b923-32c75d709492" />

# Configuring LOG01 

Deliverable 5:  Submit a screenshot of your ifconfig followed by a successful ping to google.com from log01.














