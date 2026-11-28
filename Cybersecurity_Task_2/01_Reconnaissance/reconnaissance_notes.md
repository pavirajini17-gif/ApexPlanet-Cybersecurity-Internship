# Task 2 – Reconnaissance

## Aim
To understand reconnaissance in cybersecurity.

## Definition
Reconnaissance is the process of collecting information about a target system,
network, or organization to understand its digital environment.

## Types of Reconnaissance

### Passive Reconnaissance
Collecting publicly available information without directly interacting with
the target system.

### Active Reconnaissance
Collecting information by directly interacting with a system in an authorized
testing environment.

## Importance
- Helps understand the target environment.
- Supports security risk identification.
- Helps security professionals plan assessments.
- Provides information for defensive security.

## Conclusion
Reconnaissance is an important first phase of cybersecurity assessment.
It helps security professionals understand the environment before conducting
further authorized testing.

## Practical 1 – DNS Lookup

Aim:
To understand how DNS converts domain names into IP addresses.

Tool Used:
Kali Linux Terminal – nslookup

Command:
nslookup example.com

Observation:
The DNS query was successful. It returned two IPv4 addresses
and one IPv6 address. The DNS server used was 10.121.55.122.

Result:
DNS lookup was successfully performed.

Conclusion:
DNS converts domain names into IP addresses, helping computers
locate websites on the internet.

## Practical 2 – MX Record Lookup

Aim:
To understand MX records using nslookup.

Command:
nslookup -type=MX example.com

Observation:
The DNS query returned an MX record response for example.com.
The response showed a mail exchanger value of "0 .".

Result:
The MX record lookup was performed successfully.

Conclusion:
MX records are DNS records used to identify mail servers
responsible for receiving email for a domain.

## Practical 3 – A Record Lookup

Aim:
To understand A records in DNS.

Command:
nslookup -type=A example.com

Observation:
The DNS query returned two IPv4 addresses:
104.20.23.154 and 172.66.147.243.

Result:
The A record lookup was successfully performed.

Conclusion:
A records map domain names to IPv4 addresses.

## Practical 4 – AAAA Record Lookup

Aim:
To understand AAAA records in DNS.

Command:
nslookup -type=AAAA example.com

Observation:
The DNS query returned an IPv6 address:
2606:4700:9765:72db:f276:931:ef6b:ff98

Result:
The AAAA record lookup was successfully performed.

Conclusion:
AAAA records map domain names to IPv6 addresses.

## Practical 5 – NS Record Lookup

Aim:
To understand Name Server (NS) records in DNS.

Command:
nslookup -type=NS example.com

Observation:
The DNS query returned two name servers:
elliott.ns.cloudflare.com
hera.ns.cloudflare.com

Result:
The NS record lookup was successfully performed.

Conclusion:
NS records identify the name servers responsible for
DNS information associated with a domain.

## Practical 6 – CNAME Record Lookup

Aim:
To understand CNAME records using nslookup.

Command:
nslookup -type=CNAME www.example.com

Observation:
The DNS query returned no CNAME record for www.example.com.
The output also displayed authoritative DNS information.

Result:
The CNAME lookup was performed successfully.

Conclusion:
CNAME records are used to create aliases that point one
domain name to another domain name. Not all hostnames
have CNAME records.

## Practical 7 – TXT Record Lookup

Aim:
To understand TXT records using nslookup.

Command:
nslookup -type=TXT example.com

Observation:
The DNS query returned two TXT records.
One contained a verification-like text string, and the
other contained an SPF policy: "v=spf1 -all".

Result:
The TXT record lookup was successfully performed.

Conclusion:
TXT records store text information associated with
domains and are commonly used for verification and
email security.

## DNS Record Types – Summary

- A Record: Maps a domain name to an IPv4 address.
- AAAA Record: Maps a domain name to an IPv6 address.
- MX Record: Identifies mail servers for a domain.
- NS Record: Identifies the domain's name servers.
- CNAME Record: Provides an alias for another domain name.
- TXT Record: Stores text information, often used for verification and email security.

Conclusion:
DNS records help computers find websites and provide
important information about domain services.

## Practical 8 – WHOIS Information

Aim:
To understand the purpose of WHOIS in domain research.

Theory:
WHOIS is a query service used to retrieve information
about domain name registrations.

It may provide:
- Domain registrar
- Registration date
- Expiry date
- Domain status
- Name servers

Observation:
WHOIS information helps understand the registration
and administration of a domain.

Result:
The purpose and use of WHOIS were studied.

Conclusion:
WHOIS is a useful tool for gathering domain registration
information during reconnaissance.

## Practical 9 – IP Address Basics

Aim:
To understand IPv4 and IPv6 addresses.

Theory:

IPv4:
- Uses 32 bits.
- Written as four numbers separated by dots.
- Example: 192.168.1.10

IPv6:
- Uses 128 bits.
- Written using hexadecimal numbers separated by colons.
- Example: 2001:db8::1

Observation:
IPv4 has a smaller address space, while IPv6 provides
a much larger address space.

Result:
The differences between IPv4 and IPv6 were studied.

Conclusion:
IP addresses identify devices or network interfaces
for communication over networks.

## Practical 10 – Ports and Services

Aim:
To understand network ports and services.

Theory:
A port is a logical communication endpoint used
by applications and services over a network.

Common ports:

- Port 20/21 – FTP
- Port 22 – SSH
- Port 25 – SMTP
- Port 53 – DNS
- Port 80 – HTTP
- Port 443 – HTTPS
- Port 3306 – MySQL

Observation:
Different services use different port numbers
to communicate over a network.

Result:
Common network ports and their services were studied.

Conclusion:
Ports help computers communicate with different
services over a network.

## Practical 11 – Vulnerability Assessment Basics

Aim:
To understand the purpose of vulnerability assessment.

Theory:
A vulnerability is a weakness in a system, application,
or network that could affect its security.

Vulnerability assessment is the process of identifying,
evaluating, and documenting security weaknesses.

Common vulnerability categories:
- Outdated software
- Weak authentication
- Misconfiguration
- Unpatched systems
- Insecure network services

Risk:
Risk depends on the likelihood of a weakness being
exploited and the possible impact.

Remediation:
- Update software regularly.
- Use strong authentication.
- Correct security configurations.
- Remove unnecessary services.
- Follow security best practices.

Result:
The basics of vulnerability assessment were studied.

Conclusion:
Vulnerability assessment helps organizations identify
security weaknesses and take corrective action.

## Practical 12 – CVE and CVSS

Aim:
To understand how security vulnerabilities are identified
and rated.

CVE:
CVE stands for Common Vulnerabilities and Exposures.
It provides a standard identification number for publicly
known security vulnerabilities.

CVSS:
CVSS stands for Common Vulnerability Scoring System.
It is used to measure the severity of a vulnerability.

Severity levels:
- Low
- Medium
- High
- Critical

Importance:
CVE helps identify a known vulnerability.
CVSS helps understand its severity and prioritize fixes.

Result:
CVE and CVSS concepts were studied.

Conclusion:
CVE identifiers and CVSS scores help security professionals
document, understand, and prioritize vulnerabilities.

## Practical 13 – Wireshark Network Analysis

Aim:
To understand network traffic analysis using Wireshark.

Tool Used:
Wireshark

Theory:
Wireshark captures and displays network packets.
It helps users understand how devices communicate
over a network.

It can be used to study:
- DNS queries and responses
- TCP communication
- Network protocols
- Packet information
- Communication patterns

Observation:
Network traffic contains information about
communication between devices and servers.

Result:
The purpose of Wireshark in network analysis was studied.

Conclusion:
Wireshark helps analyze network communication
and troubleshoot network-related problems.

## Practical 14 – Firewall Basics

Aim:
To understand the purpose of a firewall.

Theory:
A firewall is a security system that monitors
incoming and outgoing network traffic.

It follows security rules to allow or block
network connections.

Types of firewalls:
- Software firewall
- Hardware firewall
- Network firewall
- Host-based firewall

Functions:
- Blocks unauthorized connections.
- Controls network traffic.
- Helps protect devices from threats.
- Allows permitted communication.

Result:
The basic functions and types of firewalls were studied.

Conclusion:
Firewalls help protect systems and networks
by controlling network traffic according to security rules.
