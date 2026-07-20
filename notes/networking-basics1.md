# Networking Basics 1: IP addresses, Subnet Masks and ports

## What is an IP address?

- An IP address is an address used to identify a device on a network

- IP = Internet protocol

- Over a network computers need a way to know where info should be sent, An IP address is this way of knowing

- Like a postal address

- Network has each device connected to it having its own IP addresss.

## IPv4 Addresses

- 32 bits long

- four decimal numbers seperated by dots e.g. 192.168.1.10

- Each section is called a octet and each octet is 8 bits (8\*4 = 32)

- 8 bits = 256 possible values. We use decimal as it is easy to read

## Networks and Host parts of an IP address

- IP holds two pieces of info: Network portion and Host portion

- Network Portion identifies the network

- Host portion identifies the individual device on that network

### For example: 192.168.1.10

- Simplified interpretation: 192.168.1 = network, 10 = device

- This would mean device is host 10 on the 192.168.1 network

- Devices could all have the same 192.168.1 part if on the same network but different last octet

- How do we know what is network and what is host

## Subnet Mask

- This says what is network portion and Host portion

- A common subnet mask is 255.255.255.0. This would say first three octet are network and last is Host.

- This means two devices with ips = 192.168.1.0 and 192.168.1.20 with the same subnet mask would be on the same network as they have same network portion.

### Subnet masks in binary

- 11111111.11111111.11111111.00000000 = 255.255.255.0

- The 1 bits represent network portion and 0 bits represent the host so 24 network bits

- Subnet masks can be written using CiDR notatio (/24) this means 192.168.1.10/24 which just says first 24 bits are for the network.

### CIDR Notation

- Stands for Classless Inter-Domain Routing

#### examples

/8 = 255.0.0.0  
/16 = 255.255.0.0  
/24 = 255.255.255.0  
/32 = 255.255.255.255

- For /24 in theory there is a address range of 256 for 0 to 255.

- However two address have special purposes. 192.168.1.0 = Network address and 192.168.1.255 = Broadcast address. This leaves 254 usable host addresses.

## Why doe Subnets Exist?

- Subnets allow for networks to be divided into smaller networks

- For exmaple a uni might have: Students, Stadd and Servers

- Putting everything on one network could be difficult to manage and secure.

- Instead divide into subnets.

### example

- Students: 10.0.1.0/24
- Staff: 10.0.2.0/24
- Servers: 10.0.3.0/24

- Subnets improve: Network organisation, Security, Traffic management, Network perforamnce and access control

## What is a Port?

- IP addresses identify a device

- A port identifies a service or application running on that device

- The IP address is the building address and the port is the apartment number

- A server may run several services: SSH server, Web server, Email server

- Each service can listen on a different port

- 203.0.113.10:22 = SSH
- 203.0.113.10:80 = HTTP
- 203.0.113.10:443 = HTTPS

## Port Numbers

- port numbers range from: 0 to 65535 and are divided into several ranges

### Well-Known ports (0-1023)

- These ports are commonly used by standard network services

#### examples

- 22 = SSH
- 25 = SMTP
- 53 = DNS
- 80 = HTTP
- 443 = HTTPS

### Registered Ports (1024-49151)

- These are often used by specific applications and software

### Dynamic or Ephemeral Ports (49152-65535)

- These are normally used temporarily by client devices when creating network connections

- Depends on operating systems

## Servers listen on Ports

- A network service can listen on a port

### Example

- When a client tries to connect to 192.168.1.50:22 the operating system sees traffic for that port.
- It then gives the traffic to the application listening on that port

#### The basic process

1. Network traffic arrives
2. Destination IP identifies the device
3. Desination port identifies service
4. Operating system sends traffic to the application

if no application is listening on the port the connection may fail.

## Open and Closed Ports

- An open port means a service is listening on that port
- Port 22 OPEN could mean a SSH server is runnning

- A closed port means the device can be reached but no service or applicaiton is accepting currently on that port

- A filtered port often means that a firewall is blocking or filtering the traffic

### Example

A port scanner such as Nmap may report:

- 22/tcp open
- 80/tcp open
- 443/tcp open
  3389/tcp filtered

- This tells a security analyst which network services could be expoosed
- Important for cybersecurity because every exposed service can potentially increase a system's attack surface.

## Private IP addresses

- A private IP address are used in private networks like home or office networks
- Private IPv4 addresses are defined within specific ranges.

The private IP ranges are:
10.0.0.0 - 10.255.255.255
172.16.0.0 - 172.31.255.255
192.168.0.0 - 192.168.255.255

- Private IP addresses are not noramlly routed directly across the internet
- This means that different private networks can reuse the same address
- For example thousands of home routers may use: 192.168.1.1 but this doesn't cause conflicts because each address exists inside a seperate private network

## Public IP addresses

- A public IP address can be used on the public internet
- Typically assigned by an internet service provider (ISP)

### Example

1. Home router
2. Public IP address
3. Internet

and with devices on a network like:

- Laptop: 192.168.1.10
- Phone: 192.168.1.11
- PC: 192.168.1.12

- The home router has its one public address facing the internet like 203.0.113.50
- From the internet perspective network traffic may appear to come from the router's public IP rather than directly from each private IP address

## Private vs Public IP

- The main difference comes from where each address can be used

### Private IP address

- Used in a private network
- 192.168.1.10

#### Characteristics

- Used internally
- Can be reused by different private networks
- Not directly routed across the public interent
- Often assigned by a router or DHCP server

### Public IP address

- Used on the interent
- 8.8.8.8

#### Characteristics

- Globally reachable, subject to routing and firewalls
- Used for internet communication
- Normally assigned by an ISP or hosting provider
- Must be globally unique while publically routed

## NAT

- Stands for Network Address Translation
- NAT allows devices using private IP address to communicate with the internet through a public IP address

### Example

Imagine a home network:

- Laptop: 192.168.1.10
- Phone: 192.168.1.11
- PC: 192.168.1.12

- A router may have public IP address: 203.0.113.50
  When the laptop sends traffic to a website it flows in this order:

1. 192.168.1.10
2. router
3. 203.0.113.50
4. internet

- The router translate the private network traffic so that it can use the router's public IP address
- The router keeps track of connections so that returning traffic can be sent back to correct internal device

A simplified NAT table could look like:
192.168.1.10:52000 → 203.0.113.50:60001
192.168.1.11:53000 → 203.0.113.50:60002
192.168.1.12:54000 → 203.0.113.50:60003

This allows many devices to share one public IP address

## IP addresses and Ports together

A network connection noramlly involves:

- Source IP
- Source Port
- Destination IP
- Destination Port

### Example

- Source: 192.168.1.10:52000
- Destination: 142.250.200.14:443

This could represent a laptop connecting to a web server using HTTPS.

- The desination port is 443 because the server is running HTTPS
- The source port is 52000 which is a temporary port chosen by the client's operating system.

- The network connection can be written as: 192.168.1.10:52000 -> 142.250.200.14:443

- The source port allows the operating system to identify which application originally created the connection

## Common Ports

### Port 22 - SSH

- Stands for Secure Shell
- Used to remotely access and control another computer

#### Example

- ssh sam@192.168.1.50. This creates a SSH connection to the server
  SSH is commonly used by:
- System admins
- Network engineers
- Developers
- Security pros
- Cloud engineers

- Allows users to securely run commands on remote machines
- SSH traffic is encrypted

From a security perspective, exposed SSH services may be targeted by:

- Brute force attacks
- Password guessing
- Credential stuffing
- Exploitation of vulnerable SSH software.

SSH servers should noramlly use:

- Strong authentication
- SSH keys
- Restricted access
- Firewall rules
- Regular updates

### Port 53 - DNS

- Stands for Domain Name System
- Converts domain names into IP addresses

DNS commonly uses: UDP port 53 however can also use TCP port 53

- TCP may be used for situations such as larger DNS responses and DNS zone transfers

DNS is important in cybersecurity because attackers may abuse DNS for:

- DNS spoofing
- DNS cache poisoning
- DNS tunnelling
- Malicious domain resolution
- Command and control communication

### Port 80 = HTTP

- Stands for Hypertext Transfer Protocol
- Used to transfer web content

When a browser communicates with a web server over HTTP, it may send a request such as:

- GET/HTTP/1.1
- Host: example.com
  The server then sends a response containing the web page.

- HTTP traffic is not encrypted by default so could be modified by an attacker, for this reason modern websites noramally prefer HTTPS

### Port 443 - HTTPS

- Stands for Hypertext Transfer Protocol Secure
- Secure version of HTTP
- Uses TLS to protect communication between the client and the server

TlS provides important security properties:

- Encryption
- Integrity
- Authentication

### Port 25 - SMTP

- Stands for Simple Mail Transfer Protocol
- Used to send emails

- Important for communication between mail servers
- Poorly configured email servers may be abused for spam or email relay attacks.

### Port 3389 - RDP

- Stands for Remote Desktop Protocol
- Allows users to remotely access a graphical windows desktop

- Unlike SSH this is not a command-line based and allows users to interact with a graphical desktop

## Example: Opening a website

Imagine entering: https://example.com into a browser. The following process may happen.

### Step 1: DNS Lookup

- The computer needs the IP of example.com
- DNS query to desination port: 53 and DNS return IP address for example: 93.184.216.34

### Step 2: Connect to Web Server

- The browser connects to: 93.184.216.34:443
- 443 for HTTPS

### Step 3: Secure Connection

- The browser and server establish a secure TLS connection

### Step 4:HTTP request

- The browser sends a HTTP request through the encrypted connection.

### Step 5: Server Response

- The server sends the web page back
