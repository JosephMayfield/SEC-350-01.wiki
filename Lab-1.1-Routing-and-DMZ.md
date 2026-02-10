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

<img width="721" height="305" alt="image" src="https://github.com/user-attachments/assets/0ff0608f-e22c-473c-a1fa-9dffa7455427" />

# Configuring WEB01

Web01 is a Rocky Web Server that should be placed on the DMZ Network with the IP Address of 172.16.50.3/29.  Ensure web01’s network adapter is on the SEC350-DMZ Network.

<img width="401" height="205" alt="{B6591063-D1FE-4C2C-9E58-551596A76618}" src="https://github.com/user-attachments/assets/15c69719-7622-49c0-98b6-0329a0327374" />

You should recall how to set an IP address and hostname in Rocky Linux (SYS 255), so this process should be rather familiar.  Remember: the DMZ is a /29, and not a /24.

<img width="602" height="555" alt="image" src="https://github.com/user-attachments/assets/bbcacd85-e9e0-45d1-b291-be783a8fd09d" />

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

<img width="578" height="193" alt="image" src="https://github.com/user-attachments/assets/475242cd-a072-4446-afcc-9d0a480f7d4d" />

<img width="507" height="172" alt="{DA3F98EB-83B9-4E2C-B44C-279F507D2249}" src="https://github.com/user-attachments/assets/22f78957-1705-4b2e-bd4d-caa95c63c4af" />

# Configuring fw01 for DNS forwarding

Tell fw1 to forward DNS requests from the DMZ interface.

<img width="720" height="271" alt="{FC04FB73-3E49-4D9B-971D-7105CAD090B7}" src="https://github.com/user-attachments/assets/970d02c9-113d-4bcc-9d0d-6990541975c1" />

You should now be able to ping resolve DNS

## **Deliverable 4:  Submit a successful ping to google.com from web01, and make sure your hostname is correct as well.**

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/fa771adb-2e2c-40c9-991f-2b34528cff6b" />


<img width="707" height="210" alt="{997EDCA7-8363-41EB-ABCC-E0753B609D5C}" src="https://github.com/user-attachments/assets/6c8d9e21-89f0-4e68-b923-32c75d709492" />

# Configuring LOG01 

Configure log01 with an IP address ending in .5.  Make sure log01 is on the DMZ network.

Ensure you have set the hostname of web01 and log01 to web01-yourname and log01-yourname respectively, & create a sudo user on both.

<img width="601" height="519" alt="{EAA16CFE-813E-4D93-A72C-51D35638AAA7}" src="https://github.com/user-attachments/assets/a7087520-ddbf-4525-a5fd-141b2c5bb632" />

<img width="425" height="113" alt="{5B3596A3-2390-4297-A6D9-90DBA2C23BC1}" src="https://github.com/user-attachments/assets/f801b5de-f071-4d36-9dde-a76703b0e641" />

Deliverable 5:  Submit a screenshot of your ifconfig followed by a successful ping to google.com from log01.

<img width="693" height="535" alt="{AEBADED8-686B-4EC1-81DE-357E3935F479}" src="https://github.com/user-attachments/assets/bbf2ab27-d14e-4419-b9f9-55b218d324bb" />

# Configuring firewall on web01

Figure out how to add either the ports (80,443 TCP) or services (http, https) required for your http server.  

<img width="739" height="184" alt="{21571D6A-E000-44BB-A2E3-34B39F521F7D}" src="https://github.com/user-attachments/assets/86fad608-6dcc-4a1c-b62e-f1d21f8204f9" />

**You can use either of these, I just used all just in case :)**

`sudo dnf update -y`

`sudo dnf install httpd -y`

`sudo systemctl start httpd`

`sudo systemctl enable httpd`

`sudo systemctl status httpd`

Adjust Firewall Settings (if necessary) 

`sudo firewall-cmd --permanent --add-service=http`

`sudo firewall-cmd --permanent --add-service=https`

`sudo firewall-cmd --reload`

<img width="1283" height="355" alt="{5C84618C-E493-4EF8-8259-9F7D8D3AF7EF}" src="https://github.com/user-attachments/assets/8839ed93-b134-4022-8fc5-b5d85c9817d0" />

# Testing httpd on web01 from rw01

rw01's default gateway is 10.0.17.2; we need to tell it that any address in your DMZ should route via your firewall’s WAN interface.  We do this with a static route on rw01.  Remember, your IP address will not be the same as the one in the following illustration, so refer to your WAN assignment.  In this case, we are saying that anything addressed to the 172.16.50.0/29 network will go through the 10.0.17.1XX router.

<img width="452" height="273" alt="{4A23A2B6-FE12-4CB3-A2DE-B3B506E21588}" src="https://github.com/user-attachments/assets/99d450a3-12f5-41b6-b183-5b8089ead903" />

(Make sure to use your appropriate IP) 

Make sure to restart your network through the gui or from a privileged terminal command.

<img width="451" height="18" alt="{D61A5A64-91D5-4825-A7F7-C0780A3559A7}" src="https://github.com/user-attachments/assets/bc2acfa4-ffbe-4ea9-92c9-4de3465a42ae" />

## **Deliverable 6:  Submit a screenshot showing rw01 successfully browsing the test page on your httpd server.**

<img width="1146" height="697" alt="{14BEB7CF-452B-435E-AC9A-33EA8EBD1253}" src="https://github.com/user-attachments/assets/aba36089-cc50-4df2-b9f2-12c7ced85afe" />

# Configuring rsyslog services on log01

**NOTE: rsyslog may not be installed and running on log01. If rsyslog is not present, figure out how to install it.**

<img width="447" height="283" alt="{CA72415A-F14F-4724-9FBC-431A94A0BAE5}" src="https://github.com/user-attachments/assets/87b1db92-7d0b-4313-981c-d610afacfffa" />

`sudo dnf install rsyslog`

`sudo systemctl start rsyslog`

`sudo systemctl enable rsyslog`

`sudo systemctl enable --now rsyslog`

**Verify Installation & Status:**

`ps -ef | grep rsyslogd`

`sudo systemctl status rsyslog`

<img width="750" height="199" alt="{A463A5A8-35E4-4191-A4E3-905AEA644B77}" src="https://github.com/user-attachments/assets/b297e559-e40b-46e5-9314-5ce1f0f3f6ee" />


`sudo firewall-cmd --add-service=syslog --permanent`

`sudo firewall-cmd --reload`

**Run the `sudo firewall-cmd --list-all` command again and you should get an output like:**

<img width="462" height="267" alt="{C0878FB2-817F-44FF-A492-1A66DB7882F7}" src="https://github.com/user-attachments/assets/c5c6f636-bb18-4b82-8a6c-7e821e901d11" />

**On log01, the /etc/rsyslog.conf file needs to be modified to receive syslog messages over ports 514 tcp and udp.  Uncomment the appropriate lines (see below) and restart the rsyslog service.
NOTE: the text in the config file is simplified in newer versions than the screenshot.  Should see similar lines under Provide UDP syslog reception” and “Provides TCP syslog reception”
Just uncomment the lines in the newer config file - you do not need to change any text**


<img width="444" height="23" alt="{F7702CF2-C583-4FF1-B667-F404F3C1AC59}" src="https://github.com/user-attachments/assets/a7ea7ce9-cb5e-4034-804a-6af0e2f35936" />

<img width="502" height="157" alt="{4A6A1428-D25E-4360-A1E7-AAD9AD39F26F}" src="https://github.com/user-attachments/assets/408bc55b-b61d-4265-9a53-2b6c5fae063b" />

make sure to restart your rsyslog with 

`sudo systemctl restart rsyslog`

**You can check to see if rsyslog is listening appropriately to these ports**

<img width="879" height="166" alt="{7DD6F494-F047-498A-804E-A24D79836FE7}" src="https://github.com/user-attachments/assets/014141c4-56d8-49d3-a2b3-61e7db9d66e3" />

# Configuring rsyslog client on web01

<img width="502" height="27" alt="{D1679B17-774C-41CC-8F27-B7D11E102711}" src="https://github.com/user-attachments/assets/469668cf-6fbe-454f-a24e-c131e39f1b4d" />

<img width="816" height="37" alt="{0971D2CE-EE89-4735-BE8F-35241C48852A}" src="https://github.com/user-attachments/assets/fa567a08-b776-4289-ba71-e6cd8d65a4ee" />

# Test rsyslog messaging from web01 to log01

On log01, tail -f the /var/log/messages file

<img width="1277" height="229" alt="{6875B26D-4A24-4DCC-B300-2113B40FB86F}" src="https://github.com/user-attachments/assets/1da70564-137b-4792-8ba1-3a01377003a5" />

**On web01, use the local logger utility to send a syslog message**

<img width="517" height="37" alt="{853C56D6-DCF3-4168-BF87-A9C7F6D1B72A}" src="https://github.com/user-attachments/assets/99cf87bd-efd6-4d7b-a3bf-d448c6316eff" />

## Deliverable 7:  Take a screenshot that shows the test message arriving in log01’s /var/log/messages file from web01.  It should look like the last line:

<img width="1281" height="228" alt="{BDB00383-8917-418B-B5AB-087424121DE3}" src="https://github.com/user-attachments/assets/b8466740-a296-4766-9bf1-c29ddff2137f" />

# rw01->SSH->web01->SSH->log01

From rw01, use a SSH session to login to web01, from that SSH session login to log01.

## Deliverable 8:  Provide a screenshot that shows this layered ssh session.  It should look similar to this:

<img width="569" height="265" alt="{251E6994-466A-466A-9086-D8ABEB779260}" src="https://github.com/user-attachments/assets/48bf648b-a3f3-4f54-adac-5f9bf68519b7" />

# Deliverable 11 

<img width="1536" height="1024" alt="network diagram" src="https://github.com/user-attachments/assets/ae6b8282-4e9a-48a8-bb08-0af1d570e808" />































