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

You should see this:

<img width="735" height="475" alt="{787BA1BE-48E6-4684-879A-4C72D6ADE13E}" src="https://github.com/user-attachments/assets/b2df3dcb-c5c5-4ad6-96a6-e0ae7a11aff0" />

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

<img width="614" height="387" alt="image" src="https://github.com/user-attachments/assets/4d7b7a4a-8f66-47f8-b34a-3691af9cf264" />

<img width="402" height="116" alt="image" src="https://github.com/user-attachments/assets/bcfe3be8-94a2-49a7-b6df-bb8df5c6c04c" />

`sudo adduser joseph`

(Put in your password when prompted)

`sudo usermod -aG sudo username`

`reboot`

Then sign back in with new user and password

4. Note:  Remember that NAT source rule for DMZ?  
* * You need to do something similar for the LAN.  Also, make sure to add additional DNS forwarding entries to take in account the new listening address as well as the allowed ip addresses for the LAN.
5. Install Chrome Remote Desktop (CRD) on mgmt01.  





































