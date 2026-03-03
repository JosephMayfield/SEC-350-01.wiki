## Adding software to web01

**WAN-to-DMZ**

If not already present, we need to add a new permanent rule to Vyos such that established connections from the DMZ-to-WAN are allowed back through the WAN-to-DMZ firewall.  If that rule (typically rule 1) is not there, then add it.

Put in these commands on **FW01 VM.**

<img width="691" height="240" alt="{5DAD6D51-B5C9-4CF6-9ECD-EBF4CE63D7CE}" src="https://github.com/user-attachments/assets/329558c6-8db4-4782-ab22-8241093a8665" />

Switch to **WEB01 VM**

`Sudo yum update`

<img width="943" height="85" alt="{C7A96CE4-0970-453E-B2B1-C6AB44F7B4E4}" src="https://github.com/user-attachments/assets/71bad201-d2cd-45e0-88fa-78ed05de9eaf" />

**(This will take a bit)**

<img width="206" height="31" alt="{48AD7F5F-58CB-4912-A542-16D7C964755D}" src="https://github.com/user-attachments/assets/592b5e64-d3b6-4488-9d2c-b9e0d5c6a128" />

Then run this command provided:

`sudo dnf install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y` 

<img width="872" height="125" alt="{8CD8B2F7-5F0B-4FE0-B598-A8B3B12F12BA}" src="https://github.com/user-attachments/assets/9e8d4405-4074-4093-937e-f4b673b3f511" />











