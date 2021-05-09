# Technical Requirements
There are a few requirements needed to deploy a functioning internal API for the company.
## IP Addressing plan

![Network Plan](https://media.discordapp.net/attachments/807200387538747453/821009154617376829/unknown.png)

Before starting on planning the IP addresses, the requirement was to create the company's internal network plan. Once that was established, we have to create an IP address plan to map out how the IP addresses will be distributed across the network. We are not required to handle IP address management, but only to set up the network.

## Allowing access to internal and external services

[{Internal vs External Services}](https://rapidapi.com/blog/internal-vs-external-apis/)

It is important for end-users in both the public and the company's private network to have access to all the services installed in the network. We will need to create a server that handles both internal and external services, most notably an internal SOA.

## Web Traffic 

Since this is a toy company, WoodyToys will have orders from both clients and resellers, and their order information will pass through the company network to production and delivery. To accommodate all that, we must have a web server up and running. This web server must contain all static and dynamic websites, as well as an ERP and Intranet to manage them.

We anticipate a large amount of network traffic passing through the company, and it is important for us to be able to monitor that data. If not, a malicious attack or a surplus of data can cause server outage. A DNS resolver can help filter which are genuine connections and which ones are malicious.

## Employee Identity

Security is essential, especially for large companies who conduct business. It is important to retain data privacy and ensure that only certain employees have access to the data they are only permitted to access. For this, we will need to establish a server that houses the company's database, which holds all employees' information.

# Identifying and Analyzing Possible Solutions
## Summary
- DNS server (for DNS resolver and internal SOA)
- Web server
- Database server
- IP Address Plan

## DNS Server
Analysis of the DNS server can be found [here](https://github.com/Mathis-Dory/projet-admin/wiki/Analyse-du-service-DNS).

As mentioned in the DNS analysis, we will use BIND9 as it is the most used DNS server on the web, and can be found on most operating systems today. Also, it has both DNSSEC (a DNS reinforcement protocol) and TSIG (transaction signature), and it allows the configuration of IPv6.

## Web Server
Analysis of the Web server can be found [here](https://github.com/Mathis-Dory/projet-admin/wiki/Analyse-Web).

As mentioned in the Web analysis, we will use NGINX as it has a faster data transmission between server and client, and it is more secure due to its smaller code base.

## Database server
We will be using MySQL as it is the most popular database server on the internet. Its open-source code allows a wide range of support. It is ideal for both small and large applications. And it is fast, reliable and easy to use.

## IP Address Plan

As the public IP address for the network has already been set, we will only concern ourselves with setting the addresses of the devices in our public network. 

### DMZ Zone {172.168.0.0}
| Zone                   | IP Address  |
|------------------------|-------------|
| Web (B2B.woodytoys.be) | 172.168.0.1 |
| Web (www.woodytoys.be) | 172.168.0.2 |
| External SOA           | 172.168.0.3 |
| Mail                   | 172.168.0.4 |
| VoIP                   | 172.168.0.5 |

### Internal Services Zone {172.168.1.0}
| Zone              | IP Address  |
|-------------------|-------------|
| Database          | 172.168.1.1 |
| Internal SOA      | 172.168.1.2 |
| Internal resolver | 172.168.1.3 |
| ERP-WEB           | 172.168.1.4 |

### Enterprise {192.168.0.0}
| Zone       | IP Address  |
|------------|-------------|
| Atelier    | 192.168.1.0 |
| Direction  | 192.168.2.0 |
| Commercial | 192.168.3.0 |
| Accounting | 192.168.4.0 |
| Secretary  | 192.168.5.0 |

# Installation

## DNS Server
- [ ] Install BIND9

### DNS Resolver
- [ ] Configure files for DNS Resolver
- [ ] Configure named.conf.options file for DNS Resolver
- [ ] Create resolver with a corresponding Dockerfile

### Internal SOA
- [ ] Configure files for Internal SOA
- [ ] Create necessary configuration files
- [ ] Create a "zoning" file for Internal SOA Zone
- [ ] Create a reverse zoning file for Internal SOA Zone
- [ ] Make sure that the internal zone cannot be accessed from the outside
- [ ] Create Internal SOA with a corresponding Dockerfile

## MySQL
- [ ] Install MySQL
- [ ] Configure main database for the server