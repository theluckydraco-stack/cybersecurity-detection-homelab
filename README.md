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
2. Host Machine Specifications and Resource Allocation
3. Configuring UTM as the Hypervisor
4. Creating and Segmenting Virtual Networks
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
