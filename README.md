# Building a Cybersecurity Homelab for Detection & Monitoring on Apple Silicon

One of the challenges I’ve encountered while learning cybersecurity is having an environment where I can consistently put the concepts I learn into practice.

While several learning platforms provide structured lessons and practical exercises, I believe there’s something particularly valuable about getting your hands dirty in an environment entirely within your control. You get to make architectural decisions, configure systems, make mistakes, understand why things went wrong and learn from resolving them.

With this in mind, I decided to build a cybersecurity homelab where I could progressively develop my understanding of networking, system administration, security architecture, detection engineering and monitoring.

Although this project operates on a relatively small scale, the objective is to develop an understanding of concepts and practices applicable to larger enterprise environments.

This project draws inspiration from [Day Cyberwox’s Cybersecurity Homelab](https://blog.cyberwoxacademy.com/post/building-a-cybersecurity-homelab), adapted to the architecture and resources of my Apple Silicon MacBook.

## What is a homelab?

A homelab is a personal computing environment where you can deploy, configure, experiment with and maintain systems and technologies similar to those used in real-world IT environments.

## Contents

1. [Homelab Architecture and Network Topology](#1-homelab-architecture-and-network-topology)
   - [Network Topology](#11-network-topology)
   - [Network Segmentation](#12-network-segmentation)
   - [Infrastructure Components](#13-infrastructure-components)
   - [Security Architecture](#14-security-architecture)
2. [Host Machine Specifications and Resource Allocation](#2-host-machine-specifications-and-resource-allocation)
3. [Configuring UTM as the Hypervisor](#3-configuring-utm-as-the-hypervisor)
   - [Installing UTM](#31-installing-utm)
   - [How UTM Works](#32-how-utm-works)
4. [Creating and Segmenting Virtual Networks](#4-creating-and-segmenting-virtual-networks)
   - [Creating the Virtual Networks](#41-creating-the-virtual-networks)
   - [IP Addressing and Subnetting](#42-ip-addressing-and-subnetting)
   - [Network Interface Allocation](#43-network-interface-allocation)
5. Configuring Ubuntu Server as a Firewall and Router Using nftables
6. Configuring Ubuntu Desktop as the Simulated Attack Workstation
7. Deploying an Apache Web Server
8. Configuring Suricata for Network Intrusion Detection
9. Configuring Samba Active Directory as a Domain Controller
10. Configuring the Windows Employee Workstation
11. Deploying Wazuh for Centralised Logging and Security Monitoring
12. Implementing Log Sanitisation Using Python
13. Simulating Security Events and Validating Detections
14. Lessons Learnt and Future Improvements

## 1. Homelab Architecture and Network Topology

Before building the homelab, I wanted to establish what the environment would represent and what I intended to achieve with it.

For this project, I decided to simulate a small organisation that hosts a web application, manages employee identities and workstations, and maintains a dedicated security monitoring infrastructure.

I also wanted to understand what happens when these systems are subjected to suspicious activity and how an organisation could identify, investigate and respond to such events using the evidence available within its infrastructure.

To achieve this, I designed the following architecture.

### 1.1 Network Topology

![The firewall connects four separate networks. WS01 simulates the attacker, WS02 represents an employee, WEB01 and DC01 share the server network, and SIEM01 handles monitoring.](diagrams/network-topology.png)

### 1.2 Network Segmentation

I separated the infrastructure into four networks according to their responsibilities.

| Network | Purpose |
|---|---|
| ATTACKER-NET | Houses the simulated external attacker. |
| USER-NET | Houses the organisation’s employee workstation. |
| SERVER-NET | Hosts the organisation’s web and identity services. |
| MONITORING-NET | Houses the centralised security monitoring infrastructure. |

I deliberately placed the simulated attacker on a separate network so that traffic destined for internal systems has to cross the firewall. This gives me a point at which to observe, filter and investigate that traffic.

### 1.3 Infrastructure Components

| Host | Role | Technology | Responsibility |
|---|---|---|---|
| FW01 | Firewall | Ubuntu Server, nftables and Suricata | Route traffic between networks, enforce access rules and detect suspicious activity. |
| WS01 | Simulated attacker | Ubuntu Desktop | Generate controlled test activity from outside the organisation’s trusted networks. |
| WS02 | Employee workstation | Windows 11 Pro ARM64 | Represent an employee signing in and using the organisation’s services. |
| WEB01 | Web server | Ubuntu Server and Apache | Serve the web application and record requests and errors. |
| DC01 | Domain controller | Ubuntu Server and Samba Active Directory | Manage employee and computer accounts, authenticate users and provide DNS. |
| SIEM01 | Security monitoring | Wazuh all-in-one | Collect and analyse events from managed systems and raise alerts. |

### 1.4 Security Architecture

Another consideration I had when designing this environment was determining what information would realistically be available to the organisation during a security investigation.

During external attack simulations, I will exclude logs from the attacker’s workstation from centralised monitoring. An organisation investigating an external attack would typically have to reconstruct the activity without access to the attacker’s machine.

![The firewall, web server, employee workstation and Active Directory send logs through sanitisation before Wazuh receives them.](diagrams/security-architecture.png)

I also considered the implications of collecting and storing logs from multiple systems. Depending on the services provided, these logs could contain personal information, authentication credentials, session identifiers and other sensitive data.

Many organisations operate under data protection frameworks that govern how personal information is collected, used and stored. For instance, the [UK GDPR’s data minimisation principle](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-protection-principles/a-guide-to-the-data-protection-principles/data-minimisation/) requires organisations to limit the personal data they process to what is necessary for the intended purpose.

With this in mind, I decided to incorporate **log sanitisation** into the security architecture. This was particularly appealing to me because I was already developing a Python tool for log sanitisation. The lab gives me an opportunity to improve it and test it within a working infrastructure.

The diagram shows the intended flow once the tool is in place. I’ll first deploy Wazuh as the Security Information and Event Management (SIEM) system and examine the logs generated by synthetic activity. I’ll then adapt my tool to remove or mask unnecessary sensitive information before logs reach Wazuh, while preserving the evidence needed for monitoring and investigation.

[Back to contents](#contents)

## 2. Host Machine Specifications and Resource Allocation

I'll be using a MacBook Pro with an Apple M4 Pro chip as the host machine for this homelab. The specifications are detailed below.

| Component | Specification |
|---|---|
| Host Machine | MacBook Pro |
| Processor | Apple M4 Pro |
| Architecture | ARM64 |
| Unified Memory | 24 GB |
| Storage | 512 GB SSD |
| Available Storage | Approximately 200 GB |
| Operating System | macOS |

One consideration when designing this homelab was software compatibility with Apple Silicon. This influenced the architecture of the lab and my choice of operating systems and security tools, with preference given to those that support ARM64.

Considering the hardware resources available, I plan to allocate resources to each of the virtual machines as shown below.

![Proposed resource allocation](diagrams/resource-allocation.png)

These allocations may be adjusted as the project progresses, depending on the performance and resource requirements of each virtual machine.

[Back to contents](#contents)

## 3. Configuring UTM as the Hypervisor

Looking at the infrastructure components introduced earlier, we'll need six separate machines to build this homelab.

Traditionally, deploying these systems independently could have required six physical machines, each with its own hardware, power and maintenance requirements.

However, through **virtualisation**, we can run multiple independent virtual machines on a single physical machine.

I particularly like an analogy used by TryHackMe to explain this concept.

Imagine a ten-storey building occupied by a single person who only uses one floor. The remaining floors are largely underutilised, yet the entire building still requires maintenance.

Now imagine dividing that building into separate apartments, allowing multiple people to live independently while sharing the building's underlying infrastructure.

In our case:

- **The building** represents the physical host (MacBook Pro).
- **The apartments** represent the virtual machines.
- **The shared infrastructure** represents the available computing resources.
- **The building manager** represents the hypervisor, responsible for managing resource allocation and maintaining isolation between virtual machines.

![Updated virtualisation diagram](diagrams/virtualisation.png)

I'll be using **UTM** as my hypervisor, although other alternatives include VMware Fusion and Oracle VirtualBox. Having tried all three, I prefer UTM.

### 3.1 Installing UTM

1. [Download UTM for macOS](https://github.com/utmapp/UTM/releases/latest/download/UTM.dmg).
2. Open the downloaded `.dmg` file.
3. Drag UTM into the Applications folder.
4. Launch UTM.

### 3.2 How UTM Works

![UTM running Windows, macOS and Linux on a Mac](screenshots/utm/utm-video.gif)

[Back to contents](#contents)

## 4. Creating and Segmenting Virtual Networks

This section introduces a few networking concepts that might be unfamiliar to readers without a networking background. However, building this homelab provides an opportunity to understand how these concepts are applied in practice.

### 4.1 Creating the Virtual Networks

Imagine connecting all the machines in our infrastructure to the same network. A compromised web server could potentially communicate directly with the organisation's monitoring systems without passing through the firewall.

![On a flat network, traffic from WEB01 to Wazuh bypasses FW01.](diagrams/flat-network.png)

To limit lateral movement and control communication between machines, I divided the infrastructure into four separate networks. This practice is known as **network segmentation**.

![FW01 blocks the admin request while allowing security logs through.](diagrams/segmented-network.png)

In UTM, navigate to **Settings → Network → Host Networks** and click **Add** to create each network.

![UTM host networks](screenshots/networking/utm-host-networks.png)

### 4.2 IP Addressing and Subnetting

Every device on an IP network requires an IP address to communicate with other devices.

Traditionally, IPv4 networks were categorised into classes based on their size. The three commonly referenced classes have the following private address ranges.

| Historical class | Private address range |
|---|---|
| Class A | 10.0.0.0/8 |
| Class B | 172.16.0.0/12 |
| Class C | 192.168.0.0/16 |

Considering the relatively small number of hosts in this homelab, I decided to use the `192.168.0.0/16` private address range.

Through a process known as **subnetting**, I divided this larger address block into smaller networks, allocating addresses according to the requirements of each network.

I also deliberately differentiated each network by its third octet. For instance, an IP address beginning with `192.168.10` belongs to the user network, while one beginning with `192.168.11` falls within the address block reserved for servers.

This makes identifying networks easier when reviewing firewall rules and security logs, while keeping all four subnets within the larger `192.168.0.0/16` address block.

#### Subnet Allocation Table

| Network | Network Address | Subnet Mask | Usable Hosts | Default Gateway |
|---|---|---|---:|---|
| USER-NET | 192.168.10.0/24 | 255.255.255.0 | 254 | 192.168.10.1 |
| SERVER-NET | 192.168.11.0/29 | 255.255.255.248 | 6 | 192.168.11.1 |
| MONITORING-NET | 192.168.12.0/29 | 255.255.255.248 | 6 | 192.168.12.1 |
| ATTACKER-NET | 192.168.13.0/29 | 255.255.255.248 | 6 | 192.168.13.1 |

The `/24` and `/29` prefixes determine the size of each subnet. I allocated a larger subnet to the user network to accommodate potential growth in the number of employees.

### 4.3 Network Interface Allocation

I'll use two methods of assigning IP addresses.

- **Static:** I'll manually assign fixed IP addresses to the infrastructure components and simulated attacker.
- **Dynamic:** FW01 will automatically assign IP addresses to employee workstations using DHCP.

The first usable address in each subnet will serve as its default gateway, allowing devices to communicate with other networks through FW01.

![Updated network topology](diagrams/network-topology-ipv4.png)

If this is your first time exploring networking and everything in this section made sense to you, you have my respect!

But if you're still a little unsure, don't overthink it. Keep following along as things will become clearer as we configure these machines and see how they communicate with one another.

[Back to contents](#contents)
