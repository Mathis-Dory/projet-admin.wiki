# Technical Requirements
In order to deploy the functions mentioned above, we have a few requirements:
- Establish one or two web servers that will handle the static and dynamic websites
- Establish a database server for all data that flows through the company network (client and reseller orders, contacts, employee information, production, delivery, etc.)
- Establish one or two web servers that will serve as reverse proxy for our network

> **Reverse Proxy**
We want to use at least one server that function as a reverse proxy in our network in order to balance the workload of the internal servers. It also helps optimize the efficiency of network's internal processes, and most importantly protect the network from outside attacks. However, we said we want to use at least one reverse proxy server - if our only proxy fails due to a malicious attack or a malfunction, it can cause our whole network to crash and shut down. Therefore, having at least two would solve the problem of having a single point of failure.

# Identifying and Analyzing Possible Solutions

## Web Server Summary
A. Apache - the most common and well-known web server

B. NGINX - a high-speed open source web server

C. Microsoft IIS - Microsoft's dedicated web server

## Comparison
[{Apache vs NGINX}](https://serverguy.com/comparison/apache-vs-nginx/#:~:text=The%20main%20difference%20between%20Apache,multiple%20requests%20within%20one%20thread.)

[{Apache vs NGINX vs IIS}](https://stackshare.io/stackups/apache-httpd-vs-microsoft-iis-vs-nginx)

[{Apache vs IIS}](http://www.differencebetween.net/technology/difference-between-iis-and-apache/)

| Web Server | Basic Architecture                                                   | Performance                                                                                     | OS Support                                                          | Flexibility                                                | Security                              | Support                   |
|------------|----------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|------------------------------------------------------------|---------------------------------------|---------------------------|
| Apache     | Process-driven approach, creates a new thread for each request| Serves static content using the file-based method, processes dynamic content within the server | all Unix systems including Linux & BSD, with full support on MS-Windows | Customization of web server through dynamic modules        | Great security                        | IRC, Stack Overflow, etc. |
| NGINX      | Event-driven approach, handles multiple requests within one thread | Serves static resources without using PHP                                                      | Supports almost all Unix OS and Windows                            | Not flexible enough to support dynamic modules and loading | Better security with smaller codebase | IRC, Stack Overflow, etc. |
| IIS        |  Request-processing approach, listening for HTTP requests before creating worker processes to handle the request | Faster than Apache, consumes less CPU and handles more requests per second (note: this works best on Windows) | Windows-only system | Customizable because of Microsoft's .NET framework and ASPX, but limited in its scope | Prone to security risks due to its operating system's popularity | Microsoft Tech Support, Stack Overflow, etc.                           |

## Solution
With all the possible solutions presented, the best one would depend on the platform being used and the main services to be implemented. In this case, we will use a combination of both Apache and NGINX services. NGINX will sit in front of Apache as a reverse proxy, allowing it handle all client requests and also taking advantage of its high processing speed and ability to manage multiple connections. For static content, the files are served directly at client end. While for dynamic end, Apache will receive proxy requests from NGINX and will return the rendered page for NGINX to send to the client.

### Why Apache?
Apache is the most popular and widely-used web server available today. It is fast and highly flexible using a process-driven approach. There is massive technical support within the online community due to its popularity and its ubiquity on all operating systems and platforms. It is highly customizable through the use of dynamic modules. Finally, it has numerous security features. 

***

## Database Server

For the database server, the scope statement indicates that the source code of the dynamic websites function with both PHP and MySQL. Therefore, we must use these tools in order to deploy our websites.


# Installation
Before installing all the required software, it is necessary to have these already set up:

- [ ] Internal DNS
- [ ] VPS

### Steps
- [ ] Ensure that the DNS service is functional.
- [ ] Create HTML, CSS, and Javascript files for both static and dynamic sites.
- [ ] Create a database for your dynamic websites.
- [ ] Download Apache as your main web server.
- [ ] Download NGINX to act as your reverse proxy.
- [ ] Attribute your index page to www.woodytoys.be.
- [ ] Attribute your merchandise page to b2b.woodytoys.be.
- [ ] Verify that both your static and dynamic pages can be viewed from the company network and from the internet.
- [ ] Verify that the database is working and can be interacted with through the dynamic pages.
