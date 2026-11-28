# Wireshark Packet Analysis Report

## 1. Objective
To understand network traffic analysis and learn how Wireshark
helps monitor and examine network packets.

## 2. Tool Information
- Tool: Wireshark
- Platform: Kali Linux
- Purpose: Network packet analysis

## 3. Protocols Studied

### DNS
DNS translates domain names into IP addresses.

### HTTP
HTTP is used to transfer web content between a browser and a server.
Unencrypted HTTP traffic may expose information.

### FTP
FTP is a protocol traditionally used for transferring files.
It does not encrypt traffic by default.

### TCP
TCP provides reliable communication between network devices.

## 4. Display Filters

- `dns` — displays DNS packets.
- `http` — displays HTTP packets.
- `tcp` — displays TCP packets.
- `udp` — displays UDP packets.
- `icmp` — displays ICMP packets.

## 5. Security Observations
- Unencrypted protocols can expose information.
- HTTPS provides encryption for web communication.
- Packet analysis helps understand network behavior.
- Network monitoring can help identify suspicious activity.

## 6. Security Recommendations
- Use HTTPS instead of HTTP.
- Avoid transmitting sensitive information through unencrypted protocols.
- Use secure file-transfer protocols.
- Monitor network traffic responsibly.

## 7. Conclusion
Wireshark is a useful tool for network troubleshooting,
protocol analysis, and security monitoring.