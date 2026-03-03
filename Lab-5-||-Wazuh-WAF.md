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

Go back to **FW01:**

Run this command:

<img width="720" height="245" alt="{F31E2C42-0EDC-4E5A-B4AD-D7E88C515AFD}" src="https://github.com/user-attachments/assets/578cf538-c6ee-4601-b565-ef062cbe9aea" />

Go to **WEB01:**

Run:

`Sudo systemctl restart httpd`

`Sudo httpd -M | grep security2`

Deliverable 1.  Restart httpd on web01.  Provide two screenshots similar to the ones below that shows that the security2_module is loaded.

<img width="960" height="51" alt="{7F33ED07-CE89-4717-B5EB-220687DD51B2}" src="https://github.com/user-attachments/assets/ccf66c76-1435-41b0-a30e-1284eae6acfd" />

Find the Apache (httpd) "error_log"

To do this put in this command:

`Sudo cat /var/log/httpd/error_log | grep ModSecurity`

<img width="958" height="135" alt="{8A3AE2BB-FB9C-4B40-9731-76A4CAF46964}" src="https://github.com/user-attachments/assets/eef74277-0587-4f8b-836b-b8a3c9a43e25" />

## Testing ModSecurity

Deliverable 2.  Provide a screenshot showing that you can get to web01 from rw01.  Make sure you show you are on rw01 (hostname).  Depending on the default rules, modsecurity may not allow you to browse by IP.  If this happens, figure out how to allow IP's in urls.

**Note: If Web01 returns the sample Apache page - create a custom index.html file in /var/www/html that has your name, SEC-350, and Web-01 identified.**

Go to **RW01:**

Do this first:

`sudo apt-get update`

`sudo apt install curl`

Then:

`curl http://172.16.50.3`

<img width="432" height="375" alt="{D5770B63-916F-4966-8611-DB658CF6A41F}" src="https://github.com/user-attachments/assets/1b1fadba-b9ed-4770-907d-d00ae0af978d" />

Go to WEB01 or ssh into it on MGMT01:

Download a php webshell to /var/www/html/shell.php on web01.  Here’s a resource, but you are welcome to try your own (Tech Journal from SEC-260?).

<img width="358" height="37" alt="{319A835E-8FCF-4DA8-97B6-97AA955D4C10}" src="https://github.com/user-attachments/assets/4674c320-66c0-41ae-8655-a2ef8554e175" />

[Go Here](https://gist.github.com/joswr1ght/22f40787de19d80d110b37fb79ac3985)

<img width="577" height="238" alt="{BEF80933-60E3-440F-BBD4-A4010AB14C71}" src="https://github.com/user-attachments/assets/f4998609-8bdd-46f4-b1b0-d254380d6964" />











 
















