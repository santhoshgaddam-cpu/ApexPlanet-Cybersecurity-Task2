# Reconnaissance – Detailed Notes

## 1. Introduction

Reconnaissance is the first phase of ethical hacking and penetration testing. It is the process of collecting information about a target system, network, website, or organization before performing security testing.

The main purpose of reconnaissance is to understand the target and identify information that may help security professionals discover potential security weaknesses.

In simple words, reconnaissance means gathering information about a target before testing its security.

## 2. Why is Reconnaissance Important?

Reconnaissance is important because:

- It helps understand the target environment.
- It identifies systems connected to a network.
- It helps discover publicly available information.
- It identifies possible entry points for security testing.
- It helps security professionals plan penetration tests.
- It reduces unnecessary testing and improves accuracy.

## 3. Types of Reconnaissance

There are two main types of reconnaissance.

### A. Passive Reconnaissance

Passive reconnaissance means collecting information about a target without directly interacting with its systems.

Examples:

- Searching information using Google.
- Checking public websites.
- Finding domain registration information.
- Checking publicly available DNS records.
- Reviewing public company information.

Tools:
- Google Search
- WHOIS
- DNS lookup tools
- Shodan
- theHarvester

Advantages:
- Less interaction with the target.
- Usually difficult for the target to detect.
- Useful for initial information gathering.

### B. Active Reconnaissance

Active reconnaissance means directly interacting with the target system or network to collect information.

Examples:

- Checking whether a system is online.
- Scanning open ports.
- Identifying running services.
- Discovering network devices.

Tools:
- Nmap
- Ping
- Netcat
- Traceroute

Advantages:
- Provides more direct technical information.
- Helps identify open ports and running services.
- Supports detailed security assessments.

Note: Active reconnaissance can generate logs and alerts on the target system.

## 4. Important Reconnaissance Techniques

### 4.1 WHOIS Lookup

WHOIS is a protocol used to retrieve publicly available domain registration information.

It may provide:
- Domain registrar.
- Registration dates.
- Expiration dates.
- Nameservers.
- Registrant information, if publicly available.

Example command:

```bash
whois example.com
```

### 4.2 DNS Enumeration

DNS (Domain Name System) converts domain names into IP addresses.

DNS enumeration helps identify DNS records associated with a domain.

Common DNS records:

| Record | Purpose |
|---|---|
| A | Maps a domain to an IPv4 address |
| AAAA | Maps a domain to an IPv6 address |
| MX | Identifies mail servers |
| NS | Identifies name servers |
| CNAME | Creates a domain alias |
| TXT | Stores text information |

Example:

```bash
nslookup example.com
```

Another command:

```bash
dig example.com
```

### 4.3 Google Dorking

Google Dorking is a technique that uses advanced Google search operators to find publicly indexed information.

Common operators:

- `site:` – Searches within a specific website.
- `filetype:` – Searches for a particular file type.
- `intitle:` – Searches for words in page titles.
- `inurl:` – Searches for words in URLs.

Examples:

```text
site:example.com
```

```text
site:example.com filetype:pdf
```

These searches should be used for authorized security research and publicly accessible information only.

### 4.4 Shodan

Shodan is a search engine that indexes internet-connected devices and services.

It can help security professionals understand publicly exposed systems.

It may provide information about:
- IP addresses.
- Open ports.
- Running services.
- Server banners.
- Device types.

Website:

https://www.shodan.io/

### 4.5 Ping

Ping is a network utility used to test connectivity between two devices.

Example:

```bash
ping -c 4 192.168.159.129
```

Here:
- `ping` sends network packets.
- `-c 4` sends four packets.
- `192.168.159.129` is the target IP address.

If replies are received, the target is responding to ICMP requests.

However, no response does not always mean the system is offline because firewalls may block ICMP traffic.

## 5. Practical Reconnaissance in Kali Linux

For an authorized lab environment:

Step 1: Open Kali Linux.

Step 2: Open the terminal.

Step 3: Check your IP address.

```bash
ip addr
```

Step 4: Identify your target IP address.

For example:

```text
Metasploitable2 IP: 192.168.159.129
```

Step 5: Test connectivity.

```bash
ping -c 4 192.168.159.129
```

Step 6: Perform basic DNS research on a domain you are authorized to investigate.

```bash
nslookup example.com
```

Step 7: Record the collected information in your reconnaissance report.

## 6. Advantages of Reconnaissance

- Helps identify possible security risks.
- Provides information about the target environment.
- Supports vulnerability assessment.
- Helps plan penetration testing.
- Improves security awareness.

## 7. Conclusion

Reconnaissance is an important first phase of ethical hacking. It helps security professionals collect information about a target before performing further security testing.

Both passive and active reconnaissance techniques are useful for identifying network information, services, and possible security weaknesses.

All reconnaissance activities must be performed within an authorized scope.
