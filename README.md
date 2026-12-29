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

![The firewall, web server, employee workstation and Active Directory send logs through sanitisation before Wazuh receives them.] ![alt text](diagrams/homelab-security-arch.drawio.png)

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





## 5. Configuring Ubuntu Server as a Firewall and Router Using nftables

In Section 4, we segmented our lab into four networks. Now we need a way to route traffic between them and control what gets through. Our Ubuntu firewall will do both.

To serve as the default gateway for each subnet, it needs four internal network interfaces and an additional external interface (WAN) for internet access.
![alt text](diagrams/firewall-interfaces.png)

### 5.1 Creating the Firewall Virtual Machine

Download [Ubuntu Server 24.04 LTS for ARM64](https://ubuntu.com/download/server/arm). In UTM, select **Create a New Virtual Machine → Virtualize → Linux** and choose the ISO as your boot image.

I named the VM `FW01` and gave it **2 CPU cores, 2 GB of RAM and 20 GB of storage**.

![FW01 hardware settings in UTM](screenshots/firewall/fw01-setup.png)

Before starting the VM, open **Edit → Network**. Keep the **Shared Network** adapter for internet access. Use **New → Network** to add four adapters. For each one, select **Host Only** and choose a different **Host Network** from Section 4.

![Shared Network followed by USER-NET, SERVER-NET, MONITORING-NET and ATTACKER-NET in UTM](screenshots/firewall/fw01-adapters.png)

Keep those MAC addresses handy. We'll use them to map each adapter to its corresponding Linux interface

### 5.2 Installing Ubuntu Server

Start the VM and select **Try or Install Ubuntu Server**. Choose your language and keyboard layout, then continue to **Network configuration**.

Only the shared adapter obtained an IPv4 address via DHCP. Remember, we didn't set up DHCP on our internal networks. Leave those four interfaces as they are for now.

![Only enp0s1 receives an IPv4 address during installation](screenshots/firewall/fw01-dhcp.png)

On the VM's empty disk, I chose **Use an entire disk** with **LVM** enabled (gives more flexibility for storage allocation). Ubuntu initially gave the root filesystem 10 GB. To leave more room for Suricata and its logs, select **/ → Edit** and change the size to **17 GB**.

![Root filesystem before and after increasing its allocation to 17 GB](screenshots/firewall/fw01-storage.png)

Check the selected disk before confirming the format. I used `fw01` as the hostname and `watchman` as my username, skipped Ubuntu Pro and left OpenSSH and the optional snaps unchecked.

![Ubuntu Server installation](screenshots/firewall/the-humble-wait.gif)

*(the humble wait)*

Once the installation is complete, select **Reboot Now**.

![Installation complete](screenshots/firewall/fw01-installed.png)

To prevent the virtual machine from booting into the installer again, navigate to **CD/DVD → Clear** in UTM to eject the installation image.

![Clearing the installation image in UTM](screenshots/firewall/fw01-eject.webp)

Log in using the credentials you created during installation.

To verify that Ubuntu has recognised all five network interfaces, run:

```bash
ip -br addr
```

![Network interfaces](screenshots/firewall/fw01-interfaces.png)

Take note of the IP address assigned to the first interface. We'll need it shortly.

### 5.3 Configuring and Securing Remote Access Using SSH (Totally optional)

So, allow me to take you on a little detour here.

I wanted to be able to copy and paste commands from my MacBook to make administering the server easier, so I'll configure **Secure Shell (SSH)**, allowing me to access and manage the server directly from my MacBook's terminal.

This little detour might also be worth it, as we'll get to implement a security control along the way.

#### Installing OpenSSH Server

On our firewall, install OpenSSH Server.

```bash
sudo apt update
sudo apt install openssh-server
```

Verify that the SSH socket is active and listening for incoming connections.

```bash
sudo systemctl status ssh.socket
```

![OpenSSH listening on port 22](screenshots/firewall/fw01-socket.png)

From your host machine's terminal, establish an SSH connection using your username and the IP address we noted earlier.

```bash
ssh <username>@<firewall-ip>
```

In my case:

```bash
ssh watchman@192.168.64.7
```

Enter your Ubuntu account password when prompted.

#### SSH Hardening

Now, what if someone knew my username, SSH port **and** password?

Actually, they wouldn't even need to know my password to start guessing it, would they?

That wouldn't be good, would it?

This presents us with an opportunity to implement a security control known as **public-key authentication**.

I started by changing the default SSH port from `22` to `2027` to reduce unnecessary connection attempts targeting the default port.

On our firewall, create a custom SSH configuration file.

```bash
sudo nano /etc/ssh/sshd_config.d/10-homelab.conf
```

Add the following and save.

```text
Port 2027
```

Using the virtual machine's console, validate and apply the configuration.

```bash
sudo sshd -t
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket ssh.service
```

Changing the port alone doesn't prevent unauthorised access. That's where public-key authentication comes in.

#### Implementing Public-Key Authentication

Generate an Ed25519 key pair on your MacBook using the following command.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/homelab_ed25519
```

You'll be prompted to create a passphrase to protect your private key.

Verify that both keys have been generated.

```bash
ls -l ~/.ssh/homelab*
```

![SSH key pair generated on my MacBook](screenshots/firewall/fw01-keys.png)

- **Private key** — remains on your host machine and should never be shared.
- **Public key** — transferred to the firewall and used to verify your identity.

Transfer your public key to the firewall, replacing the placeholders with your own details.

```bash
ssh-copy-id -i ~/.ssh/homelab_ed25519.pub -p 2027 <username>@<firewall-ip>
```

This adds the public key to the user's `authorized_keys` file.

Notice the difference in file size before and after transferring the key.

![Authorised keys before and after transferring the public key](screenshots/firewall/fw01-authorized.png)

Now, whenever I attempt to establish an SSH connection, my MacBook uses its private key to generate a digital signature, which our firewall verifies using the corresponding public key.

Test the connection using your private key.

```bash
ssh -i ~/.ssh/homelab_ed25519 -p 2027 <username>@<firewall-ip>
```

The passphrase requested here unlocks your private key locally. Your Ubuntu account password is no longer required for this connection.

#### Disabling Password-Based Authentication

Having successfully tested public-key authentication, we can now disable password-based SSH authentication.

**Keep your existing SSH session open until you've verified the changes.**

Reopen the configuration file.

```bash
sudo nano /etc/ssh/sshd_config.d/10-homelab.conf
```

Update its contents to match the following.

```text
Port 2027
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
AuthenticationMethods publickey
```

This ensures that even someone who knows our username, SSH port and account password cannot authenticate without an authorised key.

Validate the configuration before applying the changes.

```bash
sudo sshd -t && sudo systemctl reload ssh.service
```

#### Validating Key-Based Authentication

To verify that the control worked as intended, I attempted to establish an SSH connection without using public-key authentication.

```bash
ssh -o PubkeyAuthentication=no -p 2027 <username>@<firewall-ip>
```

I then attempted another connection using the authorised private key.

```bash
ssh -i ~/.ssh/homelab_ed25519 -p 2027 <username>@<firewall-ip>
```

![Rejected SSH connection and successful public-key authentication](screenshots/firewall/fw01-tests.png)

As expected, the connection without an authorised key was rejected.

So, to the forever unknown percentage of you who made it through this “unnecessarily long explanation” (or so a part of me thinks) of how I implemented a security control, all because I wanted to make copying and pasting easier for myself…

I owe you one. Forever

Let's proceed to the more functional part of this section.

### 5.4 Configuring Network Interfaces Using Netplan

We'll be using Netplan, Ubuntu's network configuration utility, to assign static IPv4 addresses to the four interfaces.

```bash
ip -br link
```

![Linux interface names and MAC addresses for the five UTM adapters](screenshots/firewall/fw01-link.webp)

Create a file for the four internal networks.

```bash
sudo nano /etc/netplan/60-homelab.yaml
```

Use your own interface names if they differ. Indent with spaces.

```yaml
network:
  version: 2
  ethernets:
    enp0s2:  # USER-NET
      dhcp4: false
      addresses: [192.168.10.1/24]
    enp0s3:  # SERVER-NET
      dhcp4: false
      addresses: [192.168.11.1/29]
    enp0s4:  # MONITORING-NET
      dhcp4: false
      addresses: [192.168.12.1/29]
    enp0s5:  # ATTACKER-NET
      dhcp4: false
      addresses: [192.168.13.1/29]
```

Save the file, restrict access to its owner (sudo chmod 600...) and check the merged configuration. Make sure the shared adapter still has `dhcp4: true`.

```bash
sudo chmod 600 /etc/netplan/60-homelab.yaml
sudo netplan generate
sudo netplan get
```

![Netplan combines the existing DHCP settings with our four static addresses](screenshots/firewall/fw01-merged.webp)

I was connected over SSH, so I used `try` to give myself time to test a second SSH connection before accepting the changes. (otherwise, use `apply` directly)
![alt text](image-2.png)

```bash
sudo netplan try
```

If the new connection works, press **Enter** in the original session before the timer expires. Then verify interface addresses and the routing table 
```bash
ip -br addr
ip route
```

![All five interfaces are up. Linux has added four connected routes and retained the default route via 192.168.64.1](screenshots/firewall/fw01-routes.webp)

### 5.5 Enabling IP Forwarding (Routing Between Networks)

Although our firewall already had routes to all four internal networks, IPv4 forwarding is disabled by default.

Essentially, it knew where to send packets but wasn't configured to forward them between networks.

You can verify this using the following command.

```bash
sysctl net.ipv4.ip_forward
```

![IP forwarding disabled](screenshots/firewall/fw01-forward-off.webp)

To enable IP forwarding and ensure the configuration persists across reboots, create the following configuration file.

```bash
sudo nano /etc/sysctl.d/99-homelab.conf
```

Add the following and save.

```ini
net.ipv4.ip_forward = 1
```

![IP forwarding configuration](screenshots/firewall/fw01-forward-file.webp)

Apply the configuration and verify that IP forwarding has been enabled.

```bash
sudo sysctl -p /etc/sysctl.d/99-homelab.conf
sysctl net.ipv4.ip_forward
```

I also used `ip route get` to verify which outgoing interface (egress interface) our firewall would select to reach a device on each of our networks, including an external destination. (the machines we're trying to reach don't exist yet but the command checks how Linux would route traffic to a destination without actually sending any packets.)

```bash
ip route get 192.168.10.10
ip route get 192.168.11.2
ip route get 192.168.12.2
ip route get 192.168.13.2
ip route get 8.8.8.8
```

![IP forwarding enabled and routing decisions verified](screenshots/firewall/fw01-forward-test.webp)

As expected, each internal destination resolved to its corresponding network interface, while traffic destined for 8.8.8.8 would use the default route via 192.168.64.1 on enp0s1.

![alt text](diagrams/firewall-routing.png)

With IPv4 forwarding enabled and the routing decisions verified, we'll now configure our baseline firewall policy using **nftables** 


[Back to contents](#contents)

### 5.6 Configuring the Baseline Firewall Policy

**nftables** is a Linux packet filtering framework. Like Netplan, we'll configure it through a configuration file.

#### Understanding the Default Configuration

```bash
sudo cat /etc/nftables.conf
```
![Default nftables configuration](screenshots/firewall/fw01-nftables-default.webp)


Notice the three chains within the `inet filter` table.

| Chain | Traffic | Example |
|---|---|---|
| `input` | Destined **for** our firewall | SSH access to our firewall |
| `output` | Originating **from** our firewall | Downloading Ubuntu updates |
| `forward` | Passing **through** our firewall | A workstation accessing the internet |

Take note of **for, from and through**, and you should get it.

A typical `input` rule looks like this.

```nft
iifname "<interface>" ip saddr <source_ip> tcp dport <port> <action>
```

For example, allowing SSH access from my MacBook.

```nft
iifname "enp0s1" ip saddr 192.168.64.1 tcp dport 2027 accept
```

#### Implementing the Baseline Firewall Policy

We'll deny incoming and forwarded traffic by default, adding exceptions as we introduce new machines and services.

Back up and edit the configuration file.

```bash
sudo cp /etc/nftables.conf /etc/nftables.conf.backup
sudo nano /etc/nftables.conf
```


Replace the existing configuration with the following, adjust to match your environment.

```nft
#!/usr/sbin/nft -f

# Remove previously loaded rules
flush ruleset

# Network and management settings
define WAN = "enp0s1"
define MACBOOK = 192.168.64.1
define SSH_PORT = 2027

table inet filter {

    # Traffic destined for our firewall
    chain input {
        type filter hook input priority filter;
        policy drop;

        # Allow applications on the firewall to communicate locally
        iifname "lo" accept

        # Our lab uses IPv4 only
        meta nfproto ipv6 counter drop

        # Discard packets with an invalid connection state
        ct state invalid counter drop

        # Allow responses to requests made by our firewall,
        # such as downloading Ubuntu updates
        ct state established,related counter accept

        # Only allow SSH management from my MacBook
        iifname $WAN ip saddr $MACBOOK tcp dport $SSH_PORT counter accept

        # Allow the firewall to obtain and renew its WAN IP address
        iifname $WAN udp sport 67 udp dport 68 counter accept

        # Record denied traffic for future investigation
        # Limit logging to avoid flooding our logs
        limit rate 5/second log prefix "FW-INPUT-DROP: "
        counter drop
    }

    # Traffic passing through our firewall
    chain forward {
        type filter hook forward priority filter;
        policy drop;

        # Block communication between networks and internet
        # access until we explicitly permit them

        limit rate 5/second log prefix "FW-FORWARD-DROP: "
        counter drop
    }

    # Traffic originating from our firewall
    chain output {
        type filter hook output priority filter;
        policy accept;

        # Allow local communication
        oifname "lo" accept

        # Prevent outbound IPv6 traffic
        meta nfproto ipv6 counter drop

        # Allow outbound IPv4 connections for updates,
        # DNS resolution and other system services
    }
}
```


#### Applying the Firewall Policy

From your VM's console, validate and apply the configuration.

```bash
sudo nft -c -f /etc/nftables.conf
```

If no errors are returned, apply the configuration.

```bash
sudo nft -f /etc/nftables.conf
```

![Validating and applying firewall rules](screenshots/firewall/fw01-nftables-apply.webp)

Verify the active rules.

```bash
sudo nft list ruleset
```

![Active firewall rules](screenshots/firewall/fw01-nftables-ruleset.webp)

#### Testing the Firewall Policy

To verify that I hadn't locked myself out, I established a new SSH connection from my Mac.

```bash
ssh -i ~/.ssh/homelab_ed25519 -p 2027 <username>@<firewall-ip>
```

![Successful SSH connection](screenshots/firewall/fw01-nftables-ssh.webp)

I also tested outbound connectivity and returning traffic by requesting package updates.

```bash
sudo apt update
```

![Successful outbound connectivity](screenshots/firewall/fw01-nftables-outbound.webp)

#### Verifying Persistence

Enable nftables at boot and restart the firewall.

```bash
sudo systemctl enable --now nftables
sudo systemctl status nftables
sudo reboot
```

![nftables enabled at boot](screenshots/firewall/fw01-nftables-enabled.webp)

Reconnect via SSH and verify the configuration.

```bash
uptime
sudo nft list ruleset
sysctl net.ipv4.ip_forward
sudo systemctl status nftables --no-pager
```

![Firewall rules after reboot](screenshots/firewall/fw01-rules-persistence.webp)

![IPv4 forwarding after reboot](screenshots/firewall/fw01-forwarding-persistence.webp)

![nftables service after reboot](screenshots/firewall/fw01-service-persistence.webp)

Our firewall rules and IPv4 forwarding settings persisted across the reboot.

We'll revisit our firewall rules as we introduce other machines and services.

Next, let's deploy our attacker workstation.

[Back to contents](#contents)