# Install Syslog on Web and Log

`sudo yum install rsyslog`

`sudo systemctl status rsyslog`

# Firewall Rules on Log

`sudo firewall-cmd --permanent --add-port=514/tcp`

`sudo firewall-cmd --permanent --add-port=514/udp`

`sudo firewall-cmd --reload`

# Edit /etc/rsyslog.conf

`sudo nano /etc/rsyslog.conf`

**Uncomment the Following Lines:**

`# Provides UDP syslog reception`

`$ModLoad imudp`

`$UDPServerRun 514`

`# Provides TCP syslog reception`

`$ModLoad imtcp`

`$InputTCPServerRun 514`

`sudo systemctl restart rsyslog`

# New conf File

`sudo vim /etc/rsyslog.d/sec350.conf`

`user.notice @172.16.50.5`

`sudo systemctl restart rsyslog`

# Testing

On log01:

sudo tail -f /var/log/messages

**On web01:**

`sudo logger -t test TESTFROMWEB01TOLOG01`

**What the result should be:**

<img width="367" height="19" alt="{85E0E720-5B47-4E7C-ABB0-5BA7D1A8D6A8}" src="https://github.com/user-attachments/assets/00c429fb-aa9a-47ba-b39d-e457062606c5" />





