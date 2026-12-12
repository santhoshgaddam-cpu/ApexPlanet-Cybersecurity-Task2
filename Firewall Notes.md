# Firewall Notes

## 1. Introduction

A firewall is a network security system that monitors and controls incoming and outgoing network traffic based on predefined security rules.

It acts as a protective barrier between trusted and untrusted networks.

In simple words, a firewall checks network traffic and decides whether it should be allowed or blocked.

Firewalls are commonly used in computers, servers, routers, and enterprise networks.

## 2. Why is a Firewall Important?

A firewall is important because:

- It protects systems from unauthorized network access.
- It controls incoming and outgoing traffic.
- It blocks unwanted network connections.
- It helps reduce network security risks.
- It supports network access control.
- It helps protect internal networks.

## 3. How Does a Firewall Work?

A firewall examines network traffic and compares it against configured security rules.

Example:

Suppose a computer has a firewall rule that blocks incoming connections on a particular port.

When traffic arrives:
1. The firewall receives the network traffic.
2. It checks the configured security rules.
3. It identifies whether the traffic matches an allowed or blocked rule.
4. It permits or blocks the traffic according to the policy.

## 4. Types of Firewalls

### 4.1 Packet Filtering Firewall

A packet filtering firewall checks packets using information such as:

- Source IP address.
- Destination IP address.
- Source port.
- Destination port.
- Protocol.

It allows or blocks traffic based on predefined rules.

### 4.2 Stateful Inspection Firewall

A stateful firewall tracks active network connections.

It considers the connection state when deciding whether traffic should be allowed.

### 4.3 Proxy Firewall

A proxy firewall acts as an intermediary between a client and another network service.

It can inspect application-level communication.

### 4.4 Next-Generation Firewall (NGFW)

A next-generation firewall provides advanced security features.

Features may include:
- Deep packet inspection.
- Application awareness.
- Intrusion prevention.
- Threat intelligence integration.
- Advanced traffic control.

### 4.5 Web Application Firewall (WAF)

A WAF protects web applications by inspecting HTTP and HTTPS requests.

It can help protect against attacks such as:
- SQL injection.
- Cross-site scripting.
- Malicious HTTP requests.

A WAF is designed to protect web applications, whereas a traditional network firewall primarily controls network traffic.

## 5. Important Firewall Terms

### 5.1 Inbound Traffic

Inbound traffic means network traffic entering a system or network.

### 5.2 Outbound Traffic

Outbound traffic means network traffic leaving a system or network.

### 5.3 Allow Rule

An allow rule permits specified network traffic.

### 5.4 Deny Rule

A deny rule blocks specified network traffic.

### 5.5 Port Filtering

Port filtering controls traffic based on TCP or UDP port numbers.

### 5.6 Default Deny

Default deny means traffic is blocked unless an explicit rule allows it.

It is an important security principle.

## 6. Firewall Tools in Linux

Linux systems support several firewall management tools.

### 6.1 UFW

UFW stands for Uncomplicated Firewall.

It provides a simple command-line interface for managing firewall rules.

Check UFW status:

```bash
sudo ufw status
```

Enable UFW:

```bash
sudo ufw enable
```

Disable UFW:

```bash
sudo ufw disable
```

Allow SSH:

```bash
sudo ufw allow 22/tcp
```

Allow HTTP:

```bash
sudo ufw allow 80/tcp
```

Allow HTTPS:

```bash
sudo ufw allow 443/tcp
```

Block a port:

```bash
sudo ufw deny 23/tcp
```

Delete a rule:

```bash
sudo ufw delete deny 23/tcp
```

View numbered rules:

```bash
sudo ufw status numbered
```

Important: Before enabling a firewall on a remote system, ensure that your management connection is permitted. Otherwise, you may lose access.

### 6.2 iptables

iptables is a Linux firewall administration utility used to configure packet filtering rules.

Check existing rules:

```bash
sudo iptables -L -n -v
```

View input chain:

```bash
sudo iptables -L INPUT -n -v
```

iptables is more advanced than UFW and requires a better understanding of firewall chains and rules.

### 6.3 Windows Firewall

Windows Defender Firewall is a built-in Windows security feature.

It helps control incoming and outgoing network connections.

To open it:

1. Open the Start menu.
2. Search for Windows Defender Firewall.
3. Open the firewall settings.
4. Select Advanced Settings to manage detailed rules.
5. Review inbound and outbound rules.

## 7. Practical Firewall Lab Using Kali Linux

Objective: Understand how to check and manage firewall rules using UFW.

Step 1: Open Kali Linux.

Step 2: Open the terminal.

Step 3: Check UFW installation.

```bash
sudo ufw status
```

Step 4: If UFW is not installed, install it.

```bash
sudo apt update
sudo apt install ufw -y
```

Step 5: Allow SSH traffic.

```bash
sudo ufw allow 22/tcp
```

Step 6: Allow HTTP traffic.

```bash
sudo ufw allow 80/tcp
```

Step 7: Add a test rule to deny Telnet traffic.

```bash
sudo ufw deny 23/tcp
```

Step 8: View firewall rules.

```bash
sudo ufw status numbered
```

Step 9: Record the output.

Step 10: If this was only a temporary lab rule, remove it.

```bash
sudo ufw delete deny 23/tcp
```

Note: A firewall rule does not automatically close a service on the target. It controls whether matching network traffic is permitted through the firewall.

## 8. Firewall Best Practices

- Allow only necessary network traffic.
- Block unnecessary ports.
- Use strong firewall policies.
- Regularly review firewall rules.
- Remove unused rules.
- Monitor firewall logs.
- Apply updates regularly.
- Use default-deny policies where appropriate.
- Test changes before deploying them in production.

## 9. Advantages of Firewalls

- Helps prevent unauthorized network access.
- Controls network communication.
- Reduces exposure to unwanted connections.
- Supports network segmentation.
- Helps protect internal resources.
- Provides useful traffic logs.

## 10. Limitations of Firewalls

- Cannot prevent every type of cyberattack.
- May not detect all malicious activity.
- Incorrect configurations can create security gaps.
- Cannot replace antivirus or endpoint protection.
- Encrypted traffic can limit visibility without appropriate inspection.

## 11. Real-World Applications

Firewalls are used in:

- Corporate networks.
- Banking systems.
- Cloud infrastructure.
- Data centers.
- Government organizations.
- Educational institutions.
- Personal computers.

## 12. Conclusion

A firewall is an essential part of network security.

It monitors and controls network traffic according to configured rules. Tools such as UFW, iptables, and Windows Defender Firewall help administrators manage network access and protect systems from unauthorized connections.

Proper firewall configuration is important for maintaining a secure network environment.
