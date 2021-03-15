# Technical Requirements
There are three websites that must be deployed:
- Client management, stocks, client orders, and production - this is managed using an ERP tool only accessible in the internal network
- A main public website that presents the company's products (www.woodytoys.be)
- An order website only accessible to resellers (b2b.woodytoys.be)

These sites are already created, with the homepage as a static site and the other two serving as dynamic sites using ERP and PHP/MySQL. Because of this, the company has asked us to deploy the websites using a dedicated web server that would handle both static and dynamic sites, as well as the web requests between them, and the database.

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
