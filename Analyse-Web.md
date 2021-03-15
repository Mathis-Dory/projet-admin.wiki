# Intro
There are three websites that must be deployed:
- Client management, stocks, client orders, and production - this is managed using an ERP tool only accessible in the internal network
- A main public website that presents the company's products (www.woodytoys.be)
- An order website only accessible to resellers (b2b.woodytoys.be)

These sites are already created, with the homepage as a static site and the other two serving as dynamic sites using ERP and PHP/MySQL. 

# Technical Requirements
The company has asked us to deploy the websites, and we have a few requirements before we are able to do so and implement the requested functionalities.
- Establish one or two web servers that will handle the static and dynamic websites
- Establish a database server for the all data that flows through the company network (client and reseller orders, contacts, employee information, production, delivery, etc.)
- 

# Identifying and Analyzing Possible Solutions
## Summary
A. Apache - the most common and well-known web server

B. NGINX - a high-speed open source web server

C. Microsoft IIS - Microsoft's dedicated web server

## Comparison
### Apache
PROS
- No licensing fees (open source)
- Flexible
- High level of security
- Strong community to provide backend support
- Can run on any operating system

CONS
- Process-based

### NGINX
PROS
- Open source
- High speed
- Can be used as a reverse-proxy server
- Better in a VPS environment

CONS
- Less community support compared to Apache

### Microsoft IIS
PROS
- Microsoft support
- Access to .NET framework and ASPX scripts
- Easy integration into other Microsoft services

CONS
- Less customizable

## Solution
With all the possible solutions presented, the best one would depend on the platform being used and the main services to be implemented. In this case, we will use a combination of both Apache and NGINX services. NGINX will sit in front of Apache as a reverse proxy, allowing it handle all client requests and also taking advantage of its high processing speed and ability to manage multiple connections. For static content, the files are served directly at client end. While for dynamic end, Apache will receive proxy requests from NGINX and will return the rendered page for NGINX to send to the client.

## Installation
### Apache
1) Before installing Apache, you must download the [Visual C++ 2008 Redistributable Package](https://aka.ms/vs/15/release/vc_redist.x64.exe) and it is recommended to restart the computer to ensure changes.
2) Download the latest version of Apache using [this link](https://www.apachehaus.com/cgi-bin/download.plx).
3) Open and extract the compressed Apache download.
4) Open an "Administrator" command prompt/terminal.
5) Change to the directory where you extracted the Apache download.
6) Run the program ```httpd.exe```.
7) You will likely notice a dialogue box from the Windows Firewall noting that some features are being blocked. If this appears, place a checkmark in “PrivateNetworks…” as well as “PublicNetworks…”, and then click “Allow access.”

### NGINX
1) [Download](http://nginx.org/en/download.html) the latest mainline version of NGINX.
2) Unpack the distribution.
3) Open a command prompt.
4) Change to the directory where you unpacked the distribution.
5) Type ```start nginx``` to start the service.
