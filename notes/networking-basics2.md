# Networking Basics 2: TCP, UDP, DNS and DHCP

## Goals

1. what is TCP and why it is reliable
2. What is UDP and why it is faster but less reliable
3. What DNS does when I visit a website.
4. What DHCP does when a device joins a network
5. What happens in the background when I type a website into a browser

## What is TCP?

- Stands for Transmission Control Protocol

- Used to send data between two devices over a network when reliablity matters

- Examples include HTTP, HTTPS, SSH, SMTP, RDP, FTP

- Used when data needs to arrive correctly in order and without missing parts.

### Why is TCP reliable

- Connection setup
- Acknowledgements
- Sequence numbers
- Retransmission
- Flow control
- Congestion control
- Ordered delivery
  This means that TCP tracks what has been sent and wether it arrives

### TCP three-way handshake

- Before two devices can exchange TCP data, they create a connection using the three-way handshake
  The three steps are:

1. client -> server: SYN
2. server -> client: SYN:ACK
3. client -> server: ACK

#### Step 1: SYN

- The client sends a SYN packet to the server which basically means "I want to start a TCP connection"

##### Example

Client: 192.168.1.10  
Server: 142.250.187.196  
Destination port: 443  
Flag: SYN

The client is asking to connect to the server's HTTPS service.

#### Step 2: SYN-ACK

- The server replies with SYN-ACK which basically means "I see the request and I agree to start a connection"
- The server sends its own SYN back

#### Step 3: ACK

- The client replies with ACK which means "I got it, connection is ready"
- After this both sides can start sending data.

### TCP flags

- TCP packets contain flags that describe what the packet is doing
  Important flags  
  SYN = Start a connection  
  ACK = Acknowledge received data  
  FIN = Gracefully close a connection  
  RST = Reset/force-close a connection  
  PSH = Push data immediately  
  URG = Urgent data

- In wireshark these flags help understand what is happening in a connection

#### Example

- Lots of SYN packets with no replies could suggest scanning or connection issues
- Lots of failed SYN attempts could suggest a firewall block or unreachable service
- RST packets may show that a connection was refused or reset
- Repeated TCP retransmission may show packet loss or network instability

### TCP sequence numbers and acknowledgements

- TCP uses sequence numbers to track data
- When a sender sends data the reciever sends back an acknowledgement that says what it has recieved

#### Example

client sends bytes 1-1000  
server replies: ACK 1001

- This means I have everything up to 1000 send me byte starting at 1001.
- If something is missing. TCP can retransmit the missing data

- This is important for cybersecurity because packet loss, retransmissions and resets can explain strange network behaviour.

## What is UDP?

- Stands for User Datagram Protocol
- UDP is also a transport-layer protocol, but doesn't create a reliable connection before sending data.

UDP is:

- Connectionless
- Faster than TCP
- Lower overhead
- Doesn't guarentee delivery
- Doesn't guarentee order
- Doesn't retransmit lost packets by itself

Used when speed matters the most

- Examples include: DNS, DHCP, NTP (Time synch), VOIP (voice calls), Online gaming, QUIC/HTTP/3(modern encrypted web transport)

### Why use UDP if it is unrealiable?

- Useful because not all applications require guarenteed delivery.
- For example in audio if piece of audio is lost better to just continue. Same with gaming.
- So UDP often used for real-time traffic

## TCP analogy

TCP is like sending a tracked parcel. The sender can check: if it arrives, was it complete and was it recieved in the right order.

## UDP analogy

UDP is like shouting a message. THe sender sends it but doesn't check everything else about it that TCP checks.

## What is DNS?

- Stands for Domain Name System
- Translates human readable domains into IP-Addresses

- Basically the internet's phonebook

#### Example

If I type www.google.com my computer asks: What IP address belongs to www.google.com  
The DNS will then reply with something like: 142.250.187.196  
Then my computer can connect to that IP address.

### DNS usually uses UDP port 53

- Most DNS queries use port 53
- However, DNS can also use TCP in port 53 for some cases: when large DNS response, Zone transfers, Some reliability/security situations

### DNS Records

- Doesn't only store IP addresses
- It stores a different types of records

A = Maps a domain to an IPv4 address
AAAA = Maps a domain to an IPv6 address
CNAME = Alias from one domain to another
MX = Mail server for a domain
NS = Name server for a domain
TXT = Text record, often used for verification/security
PTR = Reverse DNS: maps IP to domain name

#### Example DNS records

A:  
example.com -> 93.184.216.34. domain to IPv4 address

CNAME:  
www.example.com -> example.com. This means www.example.com is a alias

MX:  
example.com -> mail.example.com. Tells the email systems where to send mail for that domain.

### Recursive and authoritative DNS

- There are different types of DNS servers.

#### Recursive resolver

- This is the DNS server a device usually asks first.
- It does the work of finding the answers

##### Examples

- ISP DNS servers
- Google DNS
- Cloudflare DNS
- Quad9 DNS

#### Authoritative DNS server

- This server holds the offical records for a domain
- For example: the authoritative DNS server for durham.ac.uk holds the official DNS infomation for that domain.

### DNS lookup process

When I visit a website, this is the process:

1. Browser checks its cache
2. Operating system checks its DNS cache
3. Device asks configured DNS resolver
4. Resolver may ask root DNS servers
5. Resolver may ask TLD DNS servers
6. Resolver asks authoritative DNS server
7. Resolver returns IP address to device
8. Browser connects to that IP address

### DNS caching

- DNS results are cached for fast lookup
- Means device doesn't need to query DNS everytime
- DNS records have a value called TTL (Time to live)
- TTL says how long the DNS answer should be cached in seconds

### DNS and cybersecurity

Attackers often use DNS for:

- Phising domains
- Malware command-and-control
- sus domain lookups
- data exfilteration
- domain gen algorithms
- redirecting users to fake websites

SOC analysts often investigate DNS logs to see which domains a machine contacted  
Sus DNS activity includes:

- Lots of requests to strange domains
- Domains with random looking names
- Newly registered domains
- Requests to known malicious domains
- Internal machines contacting unusual external domains.

## What is DHCP?

- Stands for Dynamic Host Configuration Protocol
- Automatically gives devices the nwetowkr settings they need to communicate.

When a device joins a network it needs info such as:

- IP address = Address on the network
- Subnet Mask = Defines which IP's are local
- Default gateway = Router used to reach other networks
- DNS server = Server used to resolve domain names
- Lease time = How long the device can use the IP address

#### Example

A laptop may join a home network  
A DHCP may give it:  
IP address: 192.168.1.25  
Subnet mask: 255.255.255.0  
Default gateway: 192.168.1.1  
DNS server: 192.168.1.1  
Lease time: 24 hours

### DHCP uses UDP

- Uses UDP because a device may not have a IP addresss yet when it starts the process
- Important DHCP ports are UDP 67(server) and UDP 68(client)

### DHCP process

Usually works thorugh four step called DORA:

1. Discover
2. Offer
3. Request
4. Acknowledge

#### Step 1 Discover

- The client broadcasts a DHCP discover message
- This means "Is there any DHCP server on this network"
- At this point the client may not have an IP address yet so it broadcasts the message to the local network.

#### Step 2 Offer

- The DHCP server replies with an offer
- This means "I can offer you this IP address and these settings"

#### Step 3 Request

- The client replies with a request
- This means "I would like to use the IP address you have offered"

#### Step 4 Ackowledge

- The DHCP server replies with an acknowledge
- This means "Yes, you can use this IP address"
- Now the device has valid network settings

### DHCP lease

- DHCP addresses are leased and not permanently owned
- A lease is a temporary assignment of a IP address
- When the Lease is close to expiring, the device tries to renew it
- This allows networks to reuse IP addresses

### DHCP for cybersecurity

- DHCP helps identify devices on a network
  Can use DHCP logs to answer questions like:
- When device has this IP address at this time
- When did a device join a network
- What MAC address requested this IP?
- Did an unknown device appear on the network?
- Was a rogue DHCP server present? (Can give fake default gate ways or DNS's)

## What happens when I visit a website

Example = htttps://www.example.com

### Step 1 Device already has network settings

- Before browsing a device needs all the info DHCP gives
- Like IP addresses and gateways
- Without these the device may not be able to reach the internet or resolve domain names

### Step 2 Browser checks cache

- Browser checks if it already knows the IP address for the website
- If True then it can skip some DNS steps

### Step 3 DNS lookup

- If the IP address is not cached the device performs a DNS lookup
- It asks "What IP address is www.example.com"
- DNS resolver replies with an IP address
- www.example.com -> 93.184.216.34 (server to contact)

### Step 4 Device checks whether desination is local or remote

- The device compares the desintation IP with its own subnet
- If desination is on the same local network, it can contact it directly
- If not the device sends the traffic to the default gateway
- For a public website probs not local so goes to router

### Step 5 ARP may be used to find the router's MAC address

- On a local network devices use MAC addresses to deliver frames.
- If my device does not know the MAC address of the default gateway, it uses ARP
- ARP = Address Resolution Protocol
- The device asks "who had 192.168.1.1" (default gateway and DNS)
- The router replies: 192.168.1.1 is at aa:bb:cc:dd:ee:ff
- Now the device can send traffic to the router at layer 2.

### Step 6 TCP connection

- For HTTPS, the browser connects to port 443 using TCP.
- The TCP three-way handshake happens:

### Step 7 TLS encryption starts

- Because HTTPS, the browser and server perform a TLS handshake
  This:
- Verify the server's identity using cert
- Agree encryption settings
- Create session keys
- Protect traffic

### Step 8 HTTP request is sent

- After the secure TLS connection the browser sends a HTTP request

#### Example

GET / HTTP/1.1
Host: www.example.com

- Just means give me homepage for this website

### Step 9 Server sends HTTP response

- Server replies with content for the website
- Browser renders the page

### Step 10 More requests may happen

- Browser may request more stuff
- Each request may involve more DNS lookups, TCP/TLS connections or reuse existing
