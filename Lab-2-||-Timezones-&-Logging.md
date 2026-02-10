<img width="625" height="92" alt="{0E2300FA-8334-4EBB-90A1-696FED7FCF79}" src="https://github.com/user-attachments/assets/db17029c-5c28-43ff-a771-6feaaed41804" />

# 1.0 RW01

The following screenshot demonstrates what we are talking about.  Though the date is set for EST, the specific log entry that may or may not be forwarded to a log server has no indication of the timezone or the year.

# 0.0 Before you start (do this on RW01, Web01, Log01)
On each Linux box, confirm rsyslog exists and is running:

`sudo systemctl status rsyslog --no-pager`

If it’s missing on any Rocky/CentOS box:

`sudo dnf -y install rsyslog`
`sudo systemctl enable --now rsyslog`

# 1.0 RW01 — Fix timestamp fidelity (timezone/offset + better precision)

Your doc says you fix RW01 by commenting out a line in /etc/rsyslog.conf, because the default format is the “traditional” timestamp that doesn’t include timezone/year. 

**1.0.1 Find the exact line you must comment out**

On RW01:

`sudo grep -n "ActionFileDefaultTemplate" /etc/rsyslog.conf`

You will usually see something like:

* `$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat`

**1.0.2 Edit the file and comment it out**

`sudo nano /etc/rsyslog.conf`

Find the line that sets the “Traditional” template and comment it:

**Before**

<img width="730" height="517" alt="image" src="https://github.com/user-attachments/assets/9eeb397c-0580-4319-aa3a-e6bf8c36726f" />

**After**

<img width="719" height="520" alt="image" src="https://github.com/user-attachments/assets/aea7f48b-de68-448e-8dd4-61958fe12269" />

If the line looks slightly different but contains **TraditionalFileFormat**, comment that one.

**1.0.3 Restart rsyslog (required)**

`sudo systemctl restart rsyslog`

`sudo systemctl status rsyslog --no-pager`

<img width="688" height="420" alt="image" src="https://github.com/user-attachments/assets/215d4ad1-f304-4421-ae30-008833bdf4ea" />

**1.0.4 Verify the new timestamp format (this is your Deliverable 1 proof)**

`logger -t test timingiseverything`

`sudo cat /var/log/syslog | grep timingiseverything`

<img width="558" height="78" alt="image" src="https://github.com/user-attachments/assets/5bd959e2-0045-46df-8b01-50732d3adc34" />

**Deliverable 1.  Provide a screenshot similar to the one below that shows increased fidelity as well as timezone/offset information on rw01.** 

<img width="666" height="99" alt="image" src="https://github.com/user-attachments/assets/2822f439-9ec1-49c8-ae45-80e81d583595" />

# 1.1 Apply changes to web01 and log01

On Web01:

`logger -t test timecheck1onWeb01`

`sudo cat /var/log/messages | grep timecheck1onWeb01`

You should see:

<img width="494" height="40" alt="image" src="https://github.com/user-attachments/assets/7014729d-7468-4935-bd99-b30e8b03f068" />

Restart rsyslog:

`sudo systemctl restart rsyslog`

`logger -t test timecheck2onWeb01`

`sudo cat /var/log/messages | grep timecheck`

Your output should look like this:

**Deliverable 2.  Provide a screenshot similar to the one below that shows increased fidelity as well as timezone/offset information for web01.  The rsyslog.conf line to comment might look slightly different than rw01.**

<img width="657" height="217" alt="image" src="https://github.com/user-attachments/assets/0f8b0fb4-81a7-4861-87e0-e025d7c5f26d" />

(Ignore the extra logs accidentley forgot to do the increased fidelity before the screenshot was captured lol)

**Deliverable 3.  Provide a screenshot similar to the one below that shows increased fidelity as well as timezone/offset information for log01.**

<img width="618" height="163" alt="image" src="https://github.com/user-attachments/assets/a9e11aa7-6ec3-442a-8bd7-e916546478e8" />

# 2.0 Set up mgmt01

mgmt01 is an xubuntu system that will be used to simplify remote management, giving you the ability to copy/paste to your internal systems to include VyOS.

1. mgmt01 should be placed on your LAN 
2. give it the appropriate IP address
3. change the default password (if you like living dangerously), and create a named administrative user.

<img width="727" height="478" alt="{F80C677A-B7C2-447E-9F5B-2A8E1DFC48C8}" src="https://github.com/user-attachments/assets/8ac4f910-e365-4fbb-8511-00d13d1f74d5" />

<img width="402" height="116" alt="image" src="https://github.com/user-attachments/assets/bcfe3be8-94a2-49a7-b6df-bb8df5c6c04c" />

`sudo adduser joseph`

(Put in your password when prompted)

`sudo usermod -aG sudo username`

`reboot`

Then sign back in with new user and password

4. Note:  Remember that NAT source rule for DMZ?  
* * You need to do something similar for the LAN.  Also, make sure to add additional DNS forwarding entries to take in account the new listening address as well as the allowed ip addresses for the LAN.

Go to fw01:

`Configure`

**Set the NAT source rule for the LAN**

`set nat source rule 20 description "LAN to WAN"`

`set nat source rule 20 outbound-interface name eth0`

`set nat source rule 20 source address 172.16.150.0/24`

`set nat source rule 20 translation address masquerade`

`commit`

`save`

`exit`

Then:

`show nat source rules`

You should see:

<img width="709" height="83" alt="{E866CB10-6BCC-4936-87E2-CB9D8FD45DBB}" src="https://github.com/user-attachments/assets/4e5647bc-35fc-43b2-ad67-76b13a4fc6b3" />

**Set DNS forwarding for the LAN**

`set service dns forwarding listen-address 172.16.150.2`

`set service dns forwarding allow-from 172.16.150.0/24`

`set service dns forwarding name-server 8.8.8.8`

`set service dns forwarding name-server 1.1.1.1`

`commit`

`save`

`exit`

Then: 

`configure`

`show service dns forwarding.`

`exit`

You should see: 

<img width="414" height="167" alt="{6ED32ECA-00B3-48F2-AE47-7815505E1CF8}" src="https://github.com/user-attachments/assets/c6ac800d-8e2f-4335-a8d0-ddaf9b6defb8" />

5. Install Chrome Remote Desktop (CRD) on mgmt01. 

On your host machine, **NOT** the VM

Go to here: 

<img width="241" height="37" alt="{4B645BAE-3049-4DD8-B1D6-8F21E65FE572}" src="https://github.com/user-attachments/assets/a060109a-7796-4ecf-b87b-7babc356a5a6" />

Then:

<img width="1208" height="649" alt="image" src="https://github.com/user-attachments/assets/c1603ae2-bada-4f0f-bcc8-afefa96a9060" />

Click:

Begin, Next, Authorize

Then:

<img width="475" height="99" alt="image" src="https://github.com/user-attachments/assets/1a03b9da-bcfa-447e-bbc5-db37ee8a3d4e" />

Copy

**Deliverable 4.  Using a Chrome remote desktop session on mgmt01, ssh into your log01's named user account, similar to the screenshot below. Provide a screenshot that shows your CRD session as well as your SSH login.**


# 3.0 log01: Log Organization

<img width="623" height="107" alt="image" src="https://github.com/user-attachments/assets/82a53dc0-9606-4987-af18-c497626fe3aa" />

We are going to back out of our changes from earlier in the lab to the main /etc/rsyslog.conf file on log01 and make a custom "drop-in" configuration file for sec350.  

<img width="595" height="189" alt="image" src="https://github.com/user-attachments/assets/a5cbd56f-48de-4ad7-b22e-954f060e727b" />

# 3.1 Custom rsyslog drop-in file

Manually typing this file is no fun, If you have figured out how to achieve full on copy paste that is the way to go. Curl this github [URL](https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf) (instead of manually entering its syntax), and make sure its file extension is .conf. Wget also works.

The config file should be saved to /etc/rsyslog.d

This configuration file (03-sec350.conf) will dynamically create and name files based upon hostname, date and process name. Input over udp 514 is associated with the RemoteDevice ruleset, which in turn uses the dynamic template configuration called “DynFile”.

# 3.2 Restart rsyslog and test

Restart the rsyslog service on log01(1), and repeat your tests from the first logging lab  by using logger on web01 (2)

<img width="788" height="345" alt="image" src="https://github.com/user-attachments/assets/e59611e9-b4f0-4017-83b6-8a2e83880dd8" />

<img width="559" height="21" alt="image" src="https://github.com/user-attachments/assets/1d658cc9-6cf6-4819-aec1-c6138690604b" />

**Deliverable 5.  Provide a screenshot that shows steps 3 and 4 from above.**

# 4.0 Web01: Logging Authorization Events

Modify the rsyslog client configuration on **web01** so that authentication events are forwarded to our log server.  **(NOTE: check your Tech Journal for web01’s client config file)**

Make sure to restart the rsyslog service on web01.  

**Reminder.  This config file entry goes on web01 not log01. **

(If you botch this, you will set up a “logging loop” that will rather quickly fill up log01's hard drive.)

<img width="593" height="59" alt="{13540A10-9F23-48DE-91B8-8ACC8FCB3969}" src="https://github.com/user-attachments/assets/dcb3cc58-afc9-43e2-bafd-927b93dea15c" />

# 4.1 rw01->ssh->web01

SSH into web01 from rw01, & make sure you type the wrong password at least once. If you've enabled keybased authentication, passwords aren't really an issue so use an invalid user instead.

<img width="550" height="308" alt="{623D024B-6C53-4953-A6BE-E9F8732EF85B}" src="https://github.com/user-attachments/assets/47e90bb7-cf09-437a-a39e-7925c8acf62f" />

**Deliverable 6.  Login to log01 via mgmt01, Take a screenshot showing the failed login from your mgmt01 linux system.**

<img width="899" height="368" alt="{E8E5ECE2-46BE-4BA8-9CE4-A298FB175199}" src="https://github.com/user-attachments/assets/7cd1a218-0c51-43a8-8aa6-892a0084a298" />

# 5.0 fw01: Logging Authorization Events

We are going to adjust the VyOS configuration to send authentication messages from fw01 to log01.  Note, VyOS does produce a ton of seemingly innocuous authentication messages which we are going to have to deal with at some point.

<img width="626" height="75" alt="{DAAE21D9-5530-495E-8F95-AB3584163D84}" src="https://github.com/user-attachments/assets/1eb83dde-61b9-4de4-9298-54c42e83c5a9" />

Changing my password

<img width="959" height="214" alt="{0A8BDC62-8968-4A4D-9F7C-309EDCD554A8}" src="https://github.com/user-attachments/assets/f718df31-02f5-4036-b3a9-c41b4f0d2464" />

Then adding the authpriv

<img width="960" height="197" alt="{59E7247A-096E-4C88-9FF9-9A928EA30B00}" src="https://github.com/user-attachments/assets/cf9ed14f-5be3-4da8-aa59-17680363a2cf" />

Exit out of VyOS repeatedly until you are forced to login again  you can do this over ssh or from the console. Login again. This should send fw01 authentication events to your log01 server. Make sure you make a mistake on one of the logins.

Then go to Log01:

<img width="275" height="189" alt="{2D1A5B9E-D521-40B3-A649-F006D0531C7F}" src="https://github.com/user-attachments/assets/2ab542d7-ccd5-46c5-a004-7dcbdde68081" />

**Deliverable 7.  Submit  a screenshot showing the tree structure of log01 /var/log/remote-syslog directory as well as the contents of a failed login message from fw01. It should look like the following screenshot. If tree is missing, install it.**

<img width="917" height="601" alt="{CA094A50-8055-4C77-B8F2-3E978F0AA847}" src="https://github.com/user-attachments/assets/08a85186-275b-4a78-9cd9-2752fdc28ffa" />

**Deliverable 8.  Update your network diagram that encompasses all of the systems and networks you have worked with thus far. This should always be included in your tech journal for each lab, and it will change over time. You can use any tool that you would like to, whether it’s Lucid Chart, Draw.io, or crayon and paper. Your network diagram should include clear representation of:**

**WAN, DMZ, and LAN**

**RW01, FW01, Web01, Mgmt01, and Log01 in the appropriate network segment**

**Connections between them where necessary**

<img width="1536" height="1024" alt="network diagram" src="https://github.com/user-attachments/assets/ca8d4ff9-8e18-441d-8dae-42833f3b5640" />

Deliverable 9.  Create a Tech Journal page on time settings for various operating system logs, you can start with xubuntu and rocky linux.  How do you enhance the logs so that time stamp information is captured? Provide a link.

[Tech Journal: Time Settings for OS Logs](https://github.com/JosephMayfield/SEC-350-01/wiki/Tech-Journal:-Time-Settings-for-OS-Logs)






























































