# Building a Security Operations Homelab on Apple Silicon.

One of the challenges I’ve encountered while learning cybersecurity is having an environment where I can consistently put the concepts I learn into practice.

While several learning platforms provide structured lessons and practical exercises, I believe there’s something particularly valuable about getting your hands dirty in an environment entirely within your control. You get to make mistakes, understand why things went wrong and learn from resolving them. And apparently, you learn more from making mistakes.

With that in mind, I decided to build a homelab, and on Apple Silicon at that, because I guess it adds a little more headache to it.

## What is a homelab?

A homelab is a personal computing environment where you can deploy, configure, experiment with and maintain systems and technologies similar to those used in real-world IT environments.

## Contents

1. [Architecture and Network Topology](#1-architecture-and-network-topology)
   - [Network Topology](#11-network-topology)
   - [Security Architecture](#12-security-architecture)
2. [Host Machine Specifications and Resource Allocation](#2-host-machine-specifications-and-resource-allocation)
3. [Configuring UTM as the Hypervisor](#3-configuring-utm-as-the-hypervisor)
   - [Installing UTM](#31-installing-utm)
4. [Creating and Segmenting Virtual Networks](#4-creating-and-segmenting-virtual-networks)
   - [Creating the Virtual Networks](#41-creating-the-virtual-networks)
   - [IP Addressing and Subnetting](#42-ip-addressing-and-subnetting)
   - [Network Interface Allocation](#43-network-interface-allocation)
5. [Configuring Ubuntu Server as a Firewall and Router Using nftables](#5-configuring-ubuntu-server-as-a-firewall-and-router-using-nftables)
   - [Creating the Firewall Virtual Machine](#51-creating-the-firewall-virtual-machine)
   - [Installing Ubuntu Server](#52-installing-ubuntu-server)
   - [Configuring and Securing Remote Access Using SSH](#53-configuring-and-securing-remote-access-using-ssh-totally-optional)
   - [Configuring Network Interfaces Using Netplan](#54-configuring-network-interfaces-using-netplan)
   - [Enabling IP Forwarding](#55-enabling-ip-forwarding-routing-between-networks)
   - [Configuring the Baseline Firewall Policy](#56-configuring-the-baseline-firewall-policy)
6. [Configuring Ubuntu Desktop as the Attack Workstation](#6-configuring-ubuntu-desktop-as-the-attack-workstation)
   - [Preparing the Virtual Machine](#61-preparing-the-virtual-machine)
   - [Connecting to ATTACKER-NET](#62-connecting-to-attacker-net)
   - [Assigning a Static IP Address](#63-assigning-a-static-ip-address)
   - [Testing the Baseline Policy](#64-testing-the-baseline-policy)
   - [Allowing the Workstation to Ping Its Gateway](#65-allowing-the-workstation-to-ping-its-gateway)
   - [Validating the Rule](#66-validating-the-rule)
   - [Detour: When the Static IP Address Disappears](#67-detour-when-the-static-ip-address-disappears)
7. Deploying an Apache Web Server
8. Configuring Suricata for Network Intrusion Detection
9. Configuring Samba Active Directory as a Domain Controller
10. Configuring the Windows Employee Workstation
11. Deploying Wazuh for Centralised Logging and Security Monitoring
12. Implementing Log Sanitisation Using Python
13. Simulating Security Events and Validating Detections
14. Lessons Learnt and Future Improvements


## 1. Homelab Architecture and Network Topology

Before starting, I wanted to establish what the environment would represent and what I want to achieve with it.

I'm simulating a small organisation that hosts a web application, manages employee identities and workstations, and monitors its own security. I'll then run simulated attacks against it to see what they look like in the logs, and how the organisation could investigate and respond.

### 1.1 Network Topology

![The firewall connects four separate networks. WS01 simulates the attacker, WS02 represents an employee, WEB01 and DC01 share the server network, and SIEM01 handles monitoring.](diagrams/network-topology.png)

The attack workstation has its own network, so its traffic has to cross the firewall, where I can allow, block or log it.



| Network | Purpose |
|---|---|
| ATTACKER-NET | Houses the attacker. |
| USER-NET | Houses the organisation’s employee workstation. |
| SERVER-NET | Hosts the organisation’s web and identity services. |
| MONITORING-NET | Houses the centralised security monitoring infrastructure. |


### Infrastructure Components

| Host | Role | Technology | Responsibility |
|---|---|---|---|
| FW01 | Firewall | Ubuntu Server, nftables and Suricata | Route traffic between networks, enforce access rules and detect suspicious activity. |
| WS01 | Simulated attacker | Ubuntu Desktop | Generate controlled test activity from outside the organisation’s trusted networks. |
| WS02 | Employee workstation | Windows 11 Pro ARM64 | Represent an employee signing in and using the organisation’s services. |
| WEB01 | Web server | Ubuntu Server and Apache | Serve the web application and record requests and errors. |
| DC01 | Domain controller | Ubuntu Server and Samba Active Directory | Manage employee and computer accounts, authenticate users and provide DNS. |
| SIEM01 | Security monitoring | Wazuh all-in-one | Collect and analyse events from managed systems and raise alerts. |

### 1.2 Security Architecture


![The firewall, web server, employee workstation and Active Directory send logs through sanitisation before Wazuh receives them.] ![alt text](diagrams/homelab-security-arch.drawio.png)

I considered the implications of collecting and storing logs from multiple systems. Depending on the services provided, these logs could contain personal information, authentication credentials, session identifiers and other sensitive data.

Many organisations operate under data protection frameworks that govern how personal information is collected, used and stored. For instance, the [UK GDPR’s data minimisation principle](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-protection-principles/a-guide-to-the-data-protection-principles/data-minimisation/) requires organisations to limit the personal data they process to what is necessary for the intended purpose.

For this reason, I'll use a Python tool I'm developing to remove or mask sensitive details before the logs reach Wazuh, while keeping the evidence needed for an investigation. It's known as log sanitisation.



[Back to contents](#contents)

## 2. Host Machine Specifications and Resource Allocation

| Component | Specification |
|---|---|
| Host Machine | MacBook Pro |
| Processor | Apple M4 Pro |
| Architecture | ARM64 |
| Unified Memory | 24 GB |
| Storage | 512 GB SSD |
| Available Storage | Approximately 200 GB |
| Operating System | macOS |



![Resource allocation](diagrams/resource-allocation.png)

I may adjust these as the project progresses.


[Back to contents](#contents)

## 3. Configuring UTM as the Hypervisor
We'll need six machines to build this homelab. Through virtualisation, we can run all of them on a single physical machine.

I particularly like TryHackMe's analogy for this.

Imagine a ten-storey building occupied by a single person who only uses one floor. The remaining floors are largely underutilised, yet the entire building still requires maintenance.

Now imagine dividing that building into separate apartments, allowing multiple people to live independently while sharing the building's underlying infrastructure.

In our case:

- **The building** represents the physical host (MacBook Pro).
- **The apartments** represent the virtual machines.
- **The shared infrastructure** represents the available computing resources.
- **The building manager**, which, apparently, is the main reason I'm explaining this as much as I am, represents the hypervisor, responsible for managing resource allocation and maintaining isolation between virtual machines.

![Updated virtualisation diagram](diagrams/virtualisation.png)

I'll be using **UTM** as my hypervisor.

### 3.1 Installing UTM

1. [Download UTM for macOS](https://github.com/utmapp/UTM/releases/latest/download/UTM.dmg).
2. Open the downloaded `.dmg` file.
3. Drag UTM into the Applications folder.
4. Launch UTM.

### How UTM Works

![UTM running Windows, macOS and Linux on a Mac](screenshots/utm/utm-video.gif)

[Back to contents](#contents)

## 4. Creating and Segmenting Virtual Networks

This section introduces a few networking concepts that might be unfamiliar to readers without a networking background. However, building this homelab provides an opportunity to understand how these concepts are applied in practice.

### 4.1 Creating the Virtual Networks

Imagine connecting all our machines to the same network. A compromised web server could communicate directly with our Wazuh server without passing through the firewall.


![On a flat network, traffic from WEB01 to Wazuh bypasses FW01.](diagrams/flat-network.png)

To limit lateral movement and control communication between machines, I divided the infrastructure into four separate networks. This practice is known as **network segmentation**.

![FW01 blocks the admin request while allowing security logs through.](diagrams/segmented-network.png)

In UTM, navigate to **Settings → Network → Host Networks** and click **Add** to create each network.

![UTM host networks](screenshots/networking/utm-host-networks.png)

### 4.2 IP Addressing and Subnetting

Every device on an IP network requires an IP address to communicate with other devices.

Traditionally, IPv4 networks were grouped into classes based on their size. These are the private address ranges in the three common classes.


| Historical class | Private address range |
|---|---|
| Class A | 10.0.0.0/8 |
| Class B | 172.16.0.0/12 |
| Class C | 192.168.0.0/16 |


Our lab only has six machines, so I chose `192.168.0.0/16` and divided it into four smaller networks. This is known as **subnetting**.

The third number identifies the network, which makes firewall rules and logs easier to read. For instance, `192.168.10.x` is on the user network, while `192.168.11.x` is a server.


#### Subnet Allocation Table

| Network | Network Address | Subnet Mask | Usable Hosts | Default Gateway |
|---|---|---|---:|---|
| USER-NET | 192.168.10.0/24 | 255.255.255.0 | 254 | 192.168.10.1 |
| SERVER-NET | 192.168.11.0/29 | 255.255.255.248 | 6 | 192.168.11.1 |
| MONITORING-NET | 192.168.12.0/29 | 255.255.255.248 | 6 | 192.168.12.1 |
| ATTACKER-NET | 192.168.13.0/29 | 255.255.255.248 | 6 | 192.168.13.1 |

The /24 and /29 prefixes set the size of each subnet. USER-NET is larger to leave room for more employees.


### 4.3 Network Interface Allocation

I'll use two methods of assigning IP addresses.

- **Static:** I'll manually assign fixed IP addresses to our firewall, servers and attack workstation.
- **Dynamic:** Our firewall will assign the employee workstation's IP address using DHCP.

The first usable address in each subnet is its default gateway, which belongs to our firewall. Machines send traffic for other networks there.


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


### 5.2 Installing Ubuntu Server

Start the VM and select **Try or Install Ubuntu Server**. Choose your language and keyboard layout, then continue to **Network configuration**.

Only the shared adapter gets an IPv4 address, because our internal networks have no DHCP. Leave those four interfaces as they are for now.


![Only enp0s1 receives an IPv4 address during installation](screenshots/firewall/fw01-dhcp.png)

On the VM's empty disk, I chose **Use an entire disk** with **LVM** enabled (it makes asier to resize storage later). Ubuntu initially gave the root filesystem 10 GB but to leave more room for Suricata and its logs, select **/ → Edit** and change the size to **17 GB**.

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

I wanted to be able to copy and paste commands from my Mac, so I'll configure **Secure Shell (SSH)**, allowing me to access and manage the server directly from my Mac's terminal.

It might also be worth it, as we'll get to implement a security control along the way.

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

This presents us with an opportunity to implement a security control known as **public-key authentication**. With it, the firewall will only accept connections from someone who has my private key.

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

Changing the port alone doesn't prevent unauthorised access, so next we'll set up the keys.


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

The file grows from 0 to 95 bytes once it contains the key.


![Authorised keys before and after transferring the public key](screenshots/firewall/fw01-authorized.png)

Now, whenever I attempt to establish an SSH connection, my MacBook uses its private key to generate a digital signature, which our firewall verifies using the corresponding public key.

Test the connection using your private key.

```bash
ssh -i ~/.ssh/homelab_ed25519 -p 2027 <username>@<firewall-ip>
```

The passphrase requested here unlocks your private key locally. Your Ubuntu account password is no longer required for this connection.

#### Disabling Password-Based Authentication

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

I tried to connect without my key.


```bash
ssh -o PubkeyAuthentication=no -p 2027 <username>@<firewall-ip>
```

Then I tried with it.


```bash
ssh -i ~/.ssh/homelab_ed25519 -p 2027 <username>@<firewall-ip>
```

![Rejected SSH connection and successful public-key authentication](screenshots/firewall/fw01-tests.png)

The connection without my key was rejected.


So, to the forever unknown percentage of you who made it through this “unnecessarily long explanation” (or so a part of me thinks) of how I implemented a security control, all because I wanted to make copying and pasting easier for myself…

I owe you one. Forever

### 5.4 Configuring Network Interfaces Using Netplan

We'll use Netplan, Ubuntu's network configuration tool, to assign static IPv4 addresses to the four internal interfaces. First, match each interface to its UTM adapter by MAC address.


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

I was connected over SSH, so I used `try`, which reverses the changes unless I accept them in time. If you're using the VM's console, use `apply` instead.

![alt text](image-2.png)

```bash
sudo netplan try
```

Open a second SSH connection. If it works, press **Enter** in the original session before the timer expires. Then check the addresses and routes.

```bash
ip -br addr
ip route
```

![All five interfaces are up. Linux has added four connected routes and retained the default route via 192.168.64.1](screenshots/firewall/fw01-routes.webp)

### 5.5 Enabling IP Forwarding (Routing Between Networks)

Although our firewall already had routes to all four internal networks, IPv4 forwarding is disabled by default.

Essentially, it knew where to send packets but wasn't configured to forward them between networks.


```bash
sysctl net.ipv4.ip_forward
```

![IP forwarding disabled](screenshots/firewall/fw01-forward-off.webp)

To enable it permanently, create the following file.

```bash
sudo nano /etc/sysctl.d/99-homelab.conf
```

Add the following and save.

```ini
net.ipv4.ip_forward = 1
```

![IP forwarding configuration](screenshots/firewall/fw01-forward-file.webp)

Apply and check it.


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

Each internal address uses its own network's interface, while `8.8.8.8` uses the default route through enp0s1.


![alt text](diagrams/firewall-routing.png)

Next, we'll  configure our baseline firewall policy using **nftables** 


[Back to contents](#contents)

### 5.6 Configuring the Baseline Firewall Policy

**nftables** Linux's built-in firewall. Like Netplan, we'll configure it through a configuration file.

#### Understanding the Default Configuration

```bash
sudo cat /etc/nftables.conf
```
![Default nftables configuration](screenshots/firewall/fw01-nftables-default.webp)


The `inet filter` table has three chains, which are lists of rules.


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

We'll drop incoming and forwarded traffic by default, then add rules as we introduce new machines.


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

To check that I hadn't locked myself out, I opened a new SSH connection from my MacBook.

```bash
ssh -i ~/.ssh/homelab_ed25519 -p 2027 <username>@<firewall-ip>
```

![Successful SSH connection](screenshots/firewall/fw01-nftables-ssh.webp)

I also checked that our firewall could still reach the internet and receive replies.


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

The rules and IPv4 forwarding were still in place after the reboot.

Next, let's set up our attack workstation.

[Back to contents](#contents)

## 6. Configuring Ubuntu Desktop as the Attack Workstation

We've set the firewall to drop any traffic we haven't allowed, but we haven't tested that from another machine yet.

In this section, we'll connect our attack workstation to ATTACKER-NET, ping our firewall and add our first rule for another machine.

### 6.1 Preparing the Virtual Machine

I already had an Ubuntu Desktop 26.04 VM, so I reused it. If you're starting from scratch, here's a quick walkthrough.

1. Download the [Ubuntu Desktop ARM64 image](https://cdimage.ubuntu.com/releases/26.04.1/release/) (`ubuntu-26.04.1-desktop-arm64.iso`).
2. In UTM, select **Create a New Virtual Machine → Virtualize → Linux** and choose the ISO as your boot image.
3. Allocate your resources. Mine has **[X] CPU cores, [X] GB of RAM and [X] GB of storage**.
4. Follow the installer, then eject the ISO using **CD/DVD → Clear**, as we did with our firewall.

Your workstation will lose internet access when we move it to ATTACKER-NET so before that happens, install nmap (port scanning) and Hydra (password guessing), then change the hostname to what you want to (`ws01` in my case).

```bash
sudo apt update
sudo apt install -y nmap hydra
sudo hostnamectl set-hostname ws01
sudo sed -i "s/$HOSTNAME/ws01/g" /etc/hosts
```

*(I changed my hostname after taking some of these screenshots, so they still show `luckydraco`.)*

### 6.2 Connecting to ATTACKER-NET

Shut down the VM. In UTM, open **Edit → Network**, change the network mode to **Host Only** and select **ATTACKER-NET**.

![WS01's only adapter connected to ATTACKER-NET](screenshots/attack-workstation/ws01-adapter.webp)

Keep this as the only adapter. A second one on Shared Network would let your workstation reach the internet without passing through our firewall.

Start the VM. If the boot seems stuck here, don't panic.

![Ubuntu waiting for a network connection during boot](screenshots/attack-workstation/ws01-boot-wait.webp)

Ubuntu is asking for an IP address, but there's no DHCP on ATTACKER-NET, so it's waiting for an answer that will never come. Give it a minute or two and it will carry on without one.

(Consider it a test of your patience.)

### 6.3 Assigning a Static IP Address

ATTACKER-NET has no DHCP, so we'll enter the address ourselves.

1. Open **Settings → Network** and select the gear icon beside the wired connection.
2. On the **IPv4** tab, change the method from **Automatic (DHCP)** to **Manual**.
3. Enter the address `192.168.13.2`, netmask `255.255.255.248` and gateway `192.168.13.1`, then select **Apply**.
4. Turn the wired connection off and on again.

![Entering the static address in Ubuntu's network settings](screenshots/attack-workstation/ws01-network-configuration.webp)

Check the address and the route.

```bash
ip -br addr
ip route
```

![WS01's static address and its default route through our firewall](screenshots/attack-workstation/ws01-routes.webp)

`enp0s1` has our static address, and the `default` line says that anything outside `192.168.13.0/29` goes to `192.168.13.1`, our firewall.

*(If your address disappears later or doesn't survive a reboot, take the [detour in 6.7](#67-detour-when-the-static-ip-address-disappears). Mine did both.)*

### 6.4 Testing the Baseline Policy

Before adding any rules, I pinged our firewall from the workstation.

```bash
ping -c 4 192.168.13.1; ip neigh show 192.168.13.1
```

![The ping fails, but WS01 has learnt the firewall's MAC address](screenshots/attack-workstation/ws01-gateway-blocked.webp)

All four pings failed. They would also fail if our firewall were switched off, so I used `ip neigh` to check that the two machines were connected.

It shows the MAC address our workstation found for `192.168.13.1`. The address, `c2:d4:d4:d7:8c:73`, belongs to our firewall's ATTACKER-NET interface, so they were connected.

Next, I searched our firewall's log for dropped packets.

```bash
sudo journalctl -k --since "5 minutes ago" | grep "FW-INPUT-DROP"
```

![Our firewall logging the dropped pings](screenshots/attack-workstation/fw01-ws01-icmp-drop.webp)

| Field | Meaning |
|---|---|
| `IN=enp0s5` | Arrived on the ATTACKER-NET interface |
| `OUT=` | Empty, so the packet was **for** our firewall |
| `SRC=192.168.13.2` | Sent by our attack workstation |
| `DST=192.168.13.1` | Sent to our firewall |
| `PROTO=ICMP TYPE=8` | An echo request, better known as a ping |

The pings reached our firewall, and the `input` chain dropped them because no rule allowed them.

### 6.5 Allowing the Workstation to Ping Its Gateway

We'll use the interface, source, destination and ICMP type from the log to write a rule that allows this ping. On our firewall, back up and edit the configuration.

```bash
sudo cp /etc/nftables.conf /etc/nftables.conf.pre-ws01
sudo nano /etc/nftables.conf
```

Add these below the existing definitions.

```nft
define ATTACKER_IF = "enp0s5"
define ATTACKER_GW = 192.168.13.1
define WS01 = 192.168.13.2
```

Then add the rule to the `input` chain, above the logging rule. nftables reads rules from top to bottom, so it would never be reached below the final drop.

```nft
        # Allow the attack workstation to ping its gateway
        iifname $ATTACKER_IF ip saddr $WS01 ip daddr $ATTACKER_GW icmp type echo-request counter accept
```

Here's what each part of the rule checks.

| Part of the rule | Meaning |
|---|---|
| `iifname $ATTACKER_IF` | It arrived on `enp0s5` |
| `ip saddr $WS01` | It came from `192.168.13.2` |
| `ip daddr $ATTACKER_GW` | It's going to `192.168.13.1` |
| `icmp type echo-request` | It's a ping |
| `counter accept` | Count it and let it in |

A packet is accepted only if it matches all four conditions. Check the file for errors before applying it.

```bash
sudo nft -c -f /etc/nftables.conf
```

![nftables rejecting my first attempt](screenshots/attack-workstation/fw01-ws01-rule-error.webp)

My first attempt had two typos I had to correct then I applied the configuration and checked the active rules.

```bash
sudo nft -f /etc/nftables.conf
sudo nft list ruleset
```

![The new rule in the input chain](screenshots/attack-workstation/fw01-ws01-ruleset.webp)

Check that your rule shows `iifname "enp0s5"`. If it shows `"ATTACKER_IF"`, the `$` is missing.

### 6.6 Validating the Rule

From the workstation, I pinged our firewall again, then two SERVER-NET addresses that should still be blocked.

```bash
ping -c 4 192.168.13.1
ping -c 4 192.168.11.1
ping -c 4 192.168.11.2
```

![Only the gateway replies](screenshots/attack-workstation/ws01-ping-results.webp)

Only `192.168.13.1` replied. Our firewall's log shows which chain dropped the other two.

![The input and forward chains dropping different pings](screenshots/attack-workstation/fw01-ws01-drop-chains.webp)

| Destination | What it is | Dropped by |
|---|---|---|
| `192.168.11.1` | Our firewall's own SERVER-NET address | `input`, because the traffic was **for** our firewall |
| `192.168.11.2` | The address reserved for our domain controller | `forward`, because the traffic was going **through** it |

We haven't built our domain controller yet, so the ping to `192.168.11.2` would have failed without a firewall. The `FW-FORWARD-DROP` entries confirm that our firewall dropped it.

I also checked how many packets the new rule had accepted.

```bash
sudo nft list chain inet filter input
```

![The new rule's counter showing one packet](screenshots/attack-workstation/fw01-ws01-counter.webp)

It counted one packet, although our workstation sent four pings and got four replies.

This is because of **connection tracking**, where our firewall remembers traffic it has already allowed. The first ping was new, so it matched our new rule. After our firewall replied, the other three counted as part of the same connection and were accepted by the `established,related` rule higher up.

Our attack workstation can now ping `192.168.13.1`, while its pings to `192.168.11.1` and `192.168.11.2` are still dropped. We'll decide what it can reach on our web server when we deploy it.

### 6.7 Detour: When the Static IP Address Disappears

You can skip this if your address survives a reboot. Mine didn't.

The address worked at first. A few minutes later, ping returned `Network is unreachable`.

![The routes are present at first, then ping reports that the network is unreachable](screenshots/attack-workstation/ws01-address-lost.webp)

This means our workstation had no route to `192.168.13.1`, so it didn't send the ping. Its IP address and routes had disappeared. I turned the wired connection back on, but after a reboot I had to enter the settings again.

To find out why, I checked the files in `/etc/netplan/`, which Ubuntu reads at every boot to configure its network.

```bash
sudo grep -r . /etc/netplan/
```

![Two Netplan files configuring the same interface](screenshots/attack-workstation/ws01-netplan-conflict.webp)

There were two files for the same interface, `enp0s1`.

| File | Created by | What it says |
|---|---|---|
| `00-installer-config.yaml` | The Ubuntu installer | `dhcp4: true` |
| `90-NM-<id>.yaml` | The settings screen | Use `192.168.13.2/29` and gateway `192.168.13.1` |

Netplan combines both files. The second one added my address but never said `dhcp4: false`, so the first one still applied. Our workstation had a static address and kept asking for another one from a DHCP server that doesn't exist.

The fix is to have one file that sets the address and turns DHCP off. Move the existing ones into a backup folder and create our own.

```bash
sudo mkdir -p /root/netplan-backup
sudo sh -c 'mv /etc/netplan/*.yaml /root/netplan-backup/'
sudo nano /etc/netplan/60-homelab.yaml
```

```yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    enp0s1:  # ATTACKER-NET
      dhcp4: false
      dhcp6: false
      addresses: [192.168.13.2/29]
      routes:
        - to: default
          via: 192.168.13.1  # Our firewall
```

`renderer: NetworkManager` tells Netplan which service should apply these settings. NetworkManager is the one Ubuntu Desktop uses.

Restrict the file to its owner, check it for errors and reboot.

```bash
sudo chmod 600 /etc/netplan/60-homelab.yaml
sudo netplan generate
sudo reboot
```

This time, there was no wait at boot and the address was still there.

![The static address and default route after a reboot, with nmap and Hydra installed](screenshots/attack-workstation/ws01-persistence.webp)

Next, let's deploy our web server.

[Back to contents](#contents)
