# Intro
There are three websites that must be deployed:
- Client management, stocks, client orders, and production - this is managed using an ERP tool only accessible in the internal network
- A main public website that presents the company's products (www.woodytoys.be)
- An order website only accessible to resellers (b2b.woodytoys.be)

These sites are already created, with the homepage as a static site and the other two serving as dynamic sites using ERP and PHP/MySQL. 

# Technical Requirements
In order to deploy the functions mentioned above, we have a few requirements:
- Establish one or two web servers that will handle the static and dynamic websites
- Establish a database server for the all data that flows through the company network (client and reseller orders, contacts, employee information, production, delivery, etc.)
- Establish one or two web servers that will serve as reverse proxy for our network

> **Reverse Proxy**
We want to use at least one server that function as a reverse proxy in our network in order to balance the workload of the internal servers. It also helps optimize the efficiency of network's internal processes, and most importantly protect the network from outside attacks. However, we said we want to use at least one reverse proxy server - if our only proxy fails due to a malicious attack or a malfunction, it can cause our whole network to crash and shut down. Therefore, having at least two would solve the problem of having a single point of failure.

# Identifying and Analyzing Possible Solutions
## Summary
A. Apache - the most common and well-known web server

B. NGINX - a high-speed open source web server

C. Microsoft IIS - Microsoft's dedicated web server

## Comparison
[{Apache vs NGINX}](https://serverguy.com/comparison/apache-vs-nginx/#:~:text=The%20main%20difference%20between%20Apache,multiple%20requests%20within%20one%20thread.)

[{Apache vs NGINX vs IIS}](https://stackshare.io/stackups/apache-httpd-vs-microsoft-iis-vs-nginx)

| Web Server | Basic Architecture                                                   | Performance                                                                                     | OS Support                                                          | Flexibility                                                | Security                              | Support                   |
|------------|----------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|------------------------------------------------------------|---------------------------------------|---------------------------|
| Apache     | -Process-driven approach -Creates a new thread for each request      | -Serves static content using the file-based method -Processes dynamic content within the server | -all Unix systems including Linux & BSD -full support on MS-Windows | Customization of web server through dynamic modules        | Great Security                        | IRC, Stack Overflow, etc. |
| NGINX      | -Event-driven approach  -Handles multiple requests within one thread | -Serves static resources without using PHP                                                      | -supports almost all Unix OS and Windows                            | Not flexible enough to support dynamic modules and loading | Better security with smaller codebase | IRC, Stack Overflow, etc. |
| IIS        |                                                                      |                                                                                                 |                                                                     |                                                            |                                       |                           |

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
