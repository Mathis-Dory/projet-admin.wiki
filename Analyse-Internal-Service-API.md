# Technical Requirements
There are four requirements needed to deploy a functioning internal API for the company.
## IP Addressing plan

![Network Plan](https://media.discordapp.net/attachments/807200387538747453/821009154617376829/unknown.png)

[{How to develop an IPv4 Address Plan}](https://afrinic.net/support/general-queries/how-to-develop-ipv4-addressing-plan#:~:text=An%20IP%20addressing%20plan%20is,that%20support%20the%20required%20services.)

Before starting on planning the IP addresses, the requirement was to create the company's internal network plan. Once that was established, we have to create an IP address plan to map out how the IP addresses will be distributed across the network. We are not required to handle IP address management, but only to set up the network.

## Allowing access to internal and external services

[{Internal vs External Services}](https://rapidapi.com/blog/internal-vs-external-apis/)

[{API Gateway}](https://www.redhat.com/en/topics/api/what-does-an-api-gateway-do#:~:text=An%20API%20gateway%20is%20an,and%20return%20the%20appropriate%20result.)

It is important for end-users in both the public and the company's private network to have access to all the services installed in the network. Because of this, there must be APIs that can handle internal services (e.g. DNS), handle external services (e.g. Web services), and allow access/transmit data between them. In order to connect all APIs, an API gateway must be used. 

## Web Traffic 

[{Website Traffic Management Info}](https://queue-it.com/online-traffic-management/)

Since this is a toy company, WoodyToys will have orders from both clients and resellers, and their order information will pass through the company network to production and delivery. We anticipate a large amount of network traffic passing through the company, and it is important for us to be able to monitor that data. If not, a malicious attack or a surplus of data can cause server outage. Having a traffic manager software is essential to monitor and protect the company network's health.

## Employee Identity

[{Identity Management}](https://blog.ipswitch.com/4-basics-of-identity-access-management-idam-that-it-pros-should-know)

Security is essential, especially for large companies who conduct business. It is important to retain data privacy and ensure that only certain employees have access to the data they are only permitted to access. Having an identity access manager will allow the company to monitor their employees and track suspicious activity.

# Identifying and Analyzing Possible Solutions
## Summary
- Identity Access Manager (IDAM)
- Network Traffic Manager
- API Gateway
- IP Addressing


## Management of Employee Identity
Protecting the company and its employees is important, so having an IDAM (Identity Access Manager) will help monitor and detect suspicious activity.

[{OneIdentity}](https://www.oneidentity.com/solutions/identity-and-access-management/)

[{Oracle}](https://www.oracle.com/be/middleware/technologies/identity-management/)

[{SailPoint}](https://www.sailpoint.com/solutions/)

**Comparison**

| IDAM Tool    | Solutions                                                                                                                                                                                                                          | Support              | Cost                                                  |
|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------|-------------------------------------------------------|
| One Identity | - Identity administration - Identity governance (making sure all employee permissions follow protocol) - Privileged access management (protecting and monitoring privileged accounts) - AD (Active Directory) Lifecycle Management | OneIdentity Forum    | Varies, must request a private meeting for discussion |
| SailPoint    | Cloud-based AI-driven identity management:  - Provision access with confidence - Protect business assets at scale - Ensure compliance with certainty                                                                               | Online support / FAQ | Varies, must contact company for more information     |
| Oracle       | - Oracle Identity Governance - Oracle Access Management - Oracle Unified Directory (all-in-one directory solution) - Oracle Internet Directory (built on the Oracle database, fully integrated with Oracle products)               | Online support       | Fusion Middleware free for download                   |

The software we will be using is Oracle's Identity Management. Oracle is an industry-leading company, with its products used universally across all operating systems. Also, its features can be integrated with Oracle's other products, allowing for easy customization. Finally, its software is readily available, unlike other cloud-based technologies who require consultation; there are downsides to this - mainly requiring autonomous setup and configuration. However, this may be better than paying a subscription for a cloud-based service.

### Installation
- [ ] Ensure you have your database set up.
- [ ] [Download](https://www.oracle.com/middleware/technologies/identity-management/downloads.html) the software.

## API Gateway

[{Top API Gateway Platforms}](https://medium.com/young-app-platform/top-10-api-gateways-for-api-management-to-try-in-2020-2488d03c0952)

[{Mulesoft AnyPoint Platform}](https://www.mulesoft.com/platform/enterprise-integration)

[{Google Cloud Apigee}](https://cloud.google.com/apigee/)

[{Axway Amplify}](https://www.axway.com/en/products/amplify-api-management-platform)

**Comparison**

| API Gateway                | Features/Principles                                                                                                                                                                                                                                                                                                                        | Cost                                  |
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------|
| Apigee API                 | - Google Cloud API Manager - Build and scale API programs with full lifecycle capabilities - AI-powered automation (ensure your APIs are always available and performing) - Deployment flexibility (choose where to host your APIs: on premise, cloud, or hybrid)                                                                          | Free trial, must contact for products |
| Axway Amplify API          | - Automated discovery of all API assets across your IT environments for central control and monitoring - API providers can protect and monitor their assets while retaining independence to use any technology they wish - Trend investigation and predictive API analysis - Pre-built development policies that simplify developers' work | Free trial, must contact for products |
| Mulesoft AnyPoint Platform | - Unified platform to monitor and manage all APIs - Design and build APIs and integrations - Can deploy APIs on any cloud - Real-time monitoring on all API activity - Automated security and layer protection                                                                                                                             | Free trial, must contact for products |

All the products mentioned here only have a free trial and requires subscription to continue their services. In this case we will use Google Cloud's Apigee API, for a number of reasons. Apigee is managed by Google, a technology conglomerate, so technical support is guaranteed. Second, being able to choose where to deploy the API is advantageous as we can plan ahead on how to maximize the efficiency of the network. Finally, automation is key to maintaining the security and performance of our API.

## Network Traffic Control
To monitor web traffic and handle high traffic surge, a network control manager must be installed.

[{Best NPM Software}](https://www.pcwdld.com/best-network-monitoring-tools-and-software)

[{Solarwinds}](https://www.solarwinds.com/network-performance-monitor?CMP=BIZ-RVW-PCWDLD-SW_WW_X_PP_PPD_LIC_EN_SNMP_SW-NPM-LM__header)

[{Datadog}](https://www.datadoghq.com/dg/monitor/network/gen/?utm_source=Advertisement&utm_medium=Advertisement&utm_campaign=PCWorld-NetworkMonitoring)

| Network Performance Monitor | Features                                                                                                                                                                                                                                                                       | Cost                                                                                |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| SolarWinds NPM              | - Automatic detection of network devices and can be deployed within an hour - Highly customizable and simplified user interface - Easy-to-use performance dashboard - Real-time network and netflow monitoring for components and devices                                      | 30-day free trial, $1995/year (subscription)                                        |
| Datadog NPM                 | - Specially designed for hybrid cloud environments - Can be extended through multiple APIs - Available on different platforms - Customizable interface                                                                                                                         | Free (up to five hosts), Pro($15/host, per month), Enterprise ($23/host, per month) |
| PRTG Network Monitor        | - Advanced infrastructure management - All data (devices, systems, traffic, etc) can be easily displayed in a summarized hierarchical view - Can monitor IT infrastructure using technology (e.g. HTTP requests, REST APIs, SQL, etc) - Can monitor devices using a mobile app | Flexible pricing plan    

As with the API Gateway, all the products mentioned here have monthly subscriptions to have continuous access to their features. Having said that, Datadog provides a gateway to their services by offering a free subscription. Also, a customizable interface and extensive API integration allows us to change the NPM to our needs.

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