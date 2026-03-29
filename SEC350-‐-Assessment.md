## Your Systems

<img width="298" height="96" alt="image" src="https://github.com/user-attachments/assets/2d2789b7-d365-4fa1-a1b1-6d4ff0748241" />

## New Passwords

<img width="624" height="131" alt="image" src="https://github.com/user-attachments/assets/3c162ca5-8ce7-42f9-b001-ce1b34aeeb64" />

## Overview

<img width="654" height="500" alt="image" src="https://github.com/user-attachments/assets/03201d8c-c254-43d4-85e2-106272100a66" />

* RW is gone; reuse that WAN IP address for Traveler
* FW1 is gone; reuse WAN IP for Edge01 and configure interfaces just as you did for FW1
* Web01 is history; replaced with a new Nginx web server using same IP as Web01
* You have a new server to assign DHCP addresses within the LAN (pick your own IP in the LAN segment)
* WKS01 obtains a leased IP from DHCP

## Network Assignments

You will see your new systems in the IP Assignments spreadsheet  on the home page of our Canvas shell (likely next to the old ones).  Be very careful with your WAN ip addresses (edge01's eth0 interface and Travelers interface).  Use your assigned IP and no one else's.

<img width="1376" height="147" alt="image" src="https://github.com/user-attachments/assets/6e37056f-8d57-4703-8388-c2aa9bf00a20" />

### edge01 setup

Login on **edge01**

<img width="832" height="232" alt="image" src="https://github.com/user-attachments/assets/3e79ca4f-d81e-44f0-8754-33e879d79d1f" />

First thing to do is setup hostname

<img width="512" height="277" alt="image" src="https://github.com/user-attachments/assets/c6fabfe9-3c32-44e4-8dcc-4b41e46fc7ef" />

Run the reboot command to apply the new hostname and commands you ran

Username should now be edge01-joseph

<img width="827" height="264" alt="image" src="https://github.com/user-attachments/assets/7e4366a0-e811-4dd2-a852-2b69832f1f4d" />

Now, let's set up the interfaces

<img width="719" height="307" alt="image" src="https://github.com/user-attachments/assets/7654f2d3-8667-4f53-8ef7-35f72bad04ce" />

Now, set up routing










