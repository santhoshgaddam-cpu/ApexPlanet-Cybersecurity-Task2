# Nmap – Detailed Notes

## 1. Introduction

Nmap stands for Network Mapper.

It is an open-source network scanning tool used by cybersecurity professionals to discover hosts, identify open ports, detect running services, and perform basic operating system detection.

Nmap is commonly used during network reconnaissance and vulnerability assessment.

In simple words, Nmap helps us understand which devices are available on a network and which services are running on them.

## 2. Why is Nmap Used?

Nmap is used for:

- Discovering active devices on a network.
- Finding open ports.
- Identifying running services.
- Detecting service versions.
- Identifying possible operating systems.
- Performing network security assessments.
- Identifying unnecessary exposed services.

## 3. Important Nmap Concepts

### 3.1 IP Address

An IP address is a unique network address assigned to a device.

Example:

```text
192.168.159.129
```

This is the example IP address of the Metasploitable2 lab machine.

### 3.2 Ports

A port is a logical communication endpoint used by network applications.

Some common ports:

| Port | Service | Purpose |
|---|---|---|
| 21 | FTP | File Transfer |
| 22 | SSH | Secure Remote Login |
| 23 | Telnet | Remote Login |
| 25 | SMTP | Email Transfer |
| 53 | DNS | Domain Name Resolution |
| 80 | HTTP | Web Communication |
| 110 | POP3 | Email Retrieval |
| 443 | HTTPS | Secure Web Communication |
| 3306 | MySQL | Database Service |

### 3.3 Open Port

An open port means an application is accepting connections on that port.

### 3.4 Closed Port

A closed port means the target is reachable, but no application is listening on that port.

### 3.5 Filtered Port

A filtered port means Nmap cannot determine whether the port is open because packet filtering or another network condition prevents a clear response.

## 4. Installing Nmap

Kali Linux usually comes with Nmap preinstalled.

Check the version:

```bash
nmap --version
```

If it is not installed:

```bash
sudo apt update
sudo apt install nmap -y
```

## 5. Important Nmap Commands

### 5.1 Basic Scan

```bash
nmap 192.168.159.129
```

Purpose:
- Scans the target's commonly scanned TCP ports.
- Identifies open, closed, and filtered ports.

### 5.2 Scan Multiple Hosts

```bash
nmap 192.168.159.129 192.168.159.130
```

Purpose:
- Scans multiple specified IP addresses.

### 5.3 Scan Specific Ports

```bash
nmap -p 21,22,80 192.168.159.129
```

Purpose:
- Scans only ports 21, 22, and 80.

### 5.4 Scan All TCP Ports

```bash
nmap -p- 192.168.159.129
```

Purpose:
- Scans all TCP port numbers from 1 to 65535.

### 5.5 Service Version Detection

```bash
nmap -sV 192.168.159.129
```

Purpose:
- Attempts to identify the services and their versions running on open ports.

### 5.6 Operating System Detection

```bash
sudo nmap -O 192.168.159.129
```

Purpose:
- Attempts to identify the target operating system using network responses.

### 5.7 SYN Scan

```bash
sudo nmap -sS 192.168.159.129
```

Purpose:
- Performs a TCP SYN scan.
- Commonly used for TCP port discovery.

### 5.8 UDP Scan

```bash
sudo nmap -sU --top-ports 20 192.168.159.129
```

Purpose:
- Scans the 20 most common UDP ports.
- UDP scanning can take longer because some services do not respond.

### 5.9 Save Scan Results

```bash
nmap -sV 192.168.159.129 -oN scan_results.txt
```

Purpose:
- Saves the scan output in a normal text file.

### 5.10 Combined Scan

```bash
sudo nmap -sS -sV -O 192.168.159.129
```

Purpose:
- Performs SYN scanning.
- Attempts service version detection.
- Attempts operating system detection.

## 6. Understanding Nmap Output

Example output:

```text
PORT     STATE  SERVICE
21/tcp   open   ftp
22/tcp   open   ssh
23/tcp   open   telnet
80/tcp   open   http
3306/tcp open   mysql
```

Explanation:

- PORT: Identifies the port number and protocol.
- STATE: Shows whether the port is open, closed, or filtered.
- SERVICE: Identifies the service associated with the port.

Important: The service name is generally based on port information and probing. Version detection provides additional details.

## 7. Practical Nmap Lab

Target: Metasploitable2

Example target IP:

```text
192.168.159.129
```

Step 1: Open Kali Linux.

Step 2: Open the terminal.

Step 3: Check the target connectivity.

```bash
ping -c 4 192.168.159.129
```

Step 4: Check Nmap installation.

```bash
nmap --version
```

Step 5: Perform a basic scan.

```bash
nmap 192.168.159.129
```

Step 6: Perform service version detection.

```bash
nmap -sV 192.168.159.129
```

Step 7: Perform operating system detection.

```bash
sudo nmap -O 192.168.159.129
```

Step 8: Save the results.

```bash
mkdir -p ~/Task2/ScanReports
```

```bash
sudo nmap -sS -sV -O 192.168.159.129 -oN ~/Task2/ScanReports/metasploitable_scan.txt
```

Step 9: View the saved results.

```bash
cat ~/Task2/ScanReports/metasploitable_scan.txt
```

## 8. Advantages of Nmap

- Open-source and free.
- Easy to use.
- Supports different scanning techniques.
- Identifies network services.
- Helps discover security weaknesses.
- Useful for penetration testing and network administration.

## 9. Conclusion

Nmap is an important network scanning tool used in ethical hacking and cybersecurity.

It helps identify active hosts, open ports, running services, and possible operating systems.

It is especially useful during network reconnaissance and vulnerability assessment.
