# Wireshark Notes

## 1. Introduction

Wireshark is an open-source network protocol analyzer used to capture and inspect network traffic.

It allows cybersecurity professionals to observe communication between devices and analyze packets traveling through a network.

In simple words, Wireshark helps us see what is happening inside network communication.

It is widely used for network troubleshooting, cybersecurity investigations, and protocol analysis.

## 2. Why is Wireshark Used?

Wireshark is used for:

- Monitoring network traffic.
- Analyzing data packets.
- Troubleshooting network problems.
- Identifying suspicious communication.
- Understanding network protocols.
- Investigating network security incidents.
- Observing DNS, TCP, UDP, HTTP, and other protocols.

## 3. What is a Network Packet?

A network packet is a formatted unit of data transmitted across a network.

A packet generally contains:
- Source address.
- Destination address.
- Protocol information.
- Control information.
- Payload data.

Wireshark captures packets and displays their details in a readable format.

## 4. Important Network Protocols

### 4.1 TCP

TCP stands for Transmission Control Protocol.

It provides reliable, connection-oriented communication.

Features:
- Reliable data transmission.
- Error detection.
- Packet ordering.
- Retransmission of lost data.

### 4.2 UDP

UDP stands for User Datagram Protocol.

It provides connectionless communication.

Features:
- Low communication overhead.
- Faster delivery in many use cases.
- No guarantee of delivery.
- No built-in retransmission.

### 4.3 HTTP

HTTP stands for Hypertext Transfer Protocol.

It is used for communication between web browsers and web servers.

Standard HTTP commonly uses port 80.

### 4.4 HTTPS

HTTPS is the secure version of HTTP.

It uses TLS to protect communication between clients and servers.

Standard HTTPS commonly uses port 443.

### 4.5 DNS

DNS stands for Domain Name System.

It converts domain names into IP addresses.

Example:

```text
www.example.com
```

DNS helps identify the IP address associated with the domain.

### 4.6 ICMP

ICMP stands for Internet Control Message Protocol.

It is used for network diagnostics and error reporting.

The ping command commonly uses ICMP Echo Request and Echo Reply messages.

## 5. Important Wireshark Interface Sections

Wireshark mainly contains three important sections.

### 5.1 Packet List Pane

Displays captured packets in a list.

It commonly shows:
- Packet number.
- Time.
- Source address.
- Destination address.
- Protocol.
- Length.
- Information.

### 5.2 Packet Details Pane

Displays detailed information about the selected packet.

It helps analyze:
- Ethernet information.
- IP information.
- TCP or UDP information.
- Application protocol details.

### 5.3 Packet Bytes Pane

Displays the raw packet data in hexadecimal and ASCII formats.

## 6. Important Wireshark Filters

Wireshark uses display filters to find specific packets.

### 6.1 Show TCP Traffic

```text
tcp
```

### 6.2 Show UDP Traffic

```text
udp
```

### 6.3 Show DNS Traffic

```text
dns
```

### 6.4 Show HTTP Traffic

```text
http
```

### 6.5 Show ICMP Traffic

```text
icmp
```

### 6.6 Filter by IP Address

```text
ip.addr == 192.168.159.129
```

### 6.7 Filter by Source IP

```text
ip.src == 192.168.159.129
```

### 6.8 Filter by Destination IP

```text
ip.dst == 192.168.159.129
```

### 6.9 Filter by TCP Port

```text
tcp.port == 80
```

### 6.10 Filter by Specific Protocol and IP

```text
icmp && ip.addr == 192.168.159.129
```

Note: These are display filters, not capture filters. They are applied after packets have been captured.

## 7. Practical Wireshark Lab in Kali Linux

Objective: Capture and analyze network packets between Kali Linux and Metasploitable2.

Example IP addresses:

```text
Kali Linux: 192.168.159.128
Metasploitable2: 192.168.159.129
```

Step 1: Open Kali Linux.

Step 2: Open Wireshark.

Step 3: Select the active network interface.

For example:

```text
eth0
```

Step 4: Start capturing packets.

Step 5: Open another terminal.

Step 6: Send packets to Metasploitable2.

```bash
ping -c 4 192.168.159.129
```

Step 7: Return to Wireshark.

You should see ICMP packets if the capture interface is correct and the traffic is visible.

Step 8: Apply the following display filter:

```text
icmp
```

Step 9: Select an ICMP packet.

Step 10: Examine its packet details.

Observe:
- Source IP address.
- Destination IP address.
- Protocol.
- Packet length.
- ICMP message type.

Step 11: Stop packet capture.

Step 12: Save the capture.

Use:

File → Save As

Save the file as:

```text
network_capture.pcapng
```

## 8. Understanding ICMP Packet Types

Common ICMP packet types:

| Type | Meaning |
|---|---|
| 0 | Echo Reply |
| 3 | Destination Unreachable |
| 8 | Echo Request |
| 11 | Time Exceeded |

When you run the ping command:
- Echo Request is sent to the target.
- Echo Reply is returned if the target responds.

## 9. Real-World Applications

Wireshark is useful for:

- Network troubleshooting.
- Detecting unusual network activity.
- Investigating suspicious connections.
- Understanding communication protocols.
- Identifying DNS issues.
- Troubleshooting packet loss.
- Analyzing network performance.

## 10. Advantages of Wireshark

- Free and open-source.
- Supports many network protocols.
- Provides detailed packet analysis.
- Easy-to-use graphical interface.
- Useful for learning networking.
- Supports packet capture and saving.

## 11. Limitations

- Large packet captures can consume significant resources.
- Encrypted traffic generally does not expose its protected application content.
- Requires networking knowledge for advanced analysis.
- Captured traffic may contain sensitive information.

## 12. Conclusion

Wireshark is an important network analysis tool used in cybersecurity.

It helps users capture, inspect, and analyze network packets. It is especially useful for troubleshooting network problems and understanding communication between devices.
