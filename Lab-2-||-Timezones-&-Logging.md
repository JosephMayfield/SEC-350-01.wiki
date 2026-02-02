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












