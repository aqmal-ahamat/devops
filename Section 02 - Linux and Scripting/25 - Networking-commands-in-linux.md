# Networking Commands in Linux

## Objectives

- Master essential Linux networking commands for configuration and troubleshooting.
- Learn to monitor network activity, connectivity, and latency.
- Understand how to manage remote connections and secure file transfers.
- Perform DNS queries and resolve domain names effectively.

## Instructions

### 1. Network Interface Configuration (`ifconfig`)

The `ifconfig` command is used to display or configure network interfaces. It provides a detailed snapshot of the system's networking setup.

- **Command:** `ifconfig`
- **Key Output Details:**
    - **Interface Name:** e.g., `eth0` (Ethernet), `lo` (Loopback).
    - **Flags:** Indicates state (UP, RUNNING, BROADCAST, MULTICAST).
    - **MTU:** Maximum Transmission Unit (packet size limit).
    - **inet:** The IPv4 address of the instance.
    - **netmask:** Defines the network and host portions of the IP.
    - **ether:** The MAC address (hardware ID).
    - **RX/TX packets:** Statistics on received and transmitted data, including errors or collisions.
    - **Loopback (`lo`):** Virtual interface for the computer to communicate with itself (testing/troubleshooting).

### 2. Connectivity Testing (`ping`)

Use `ping` to check the reachability and latency of a remote host.

- **Syntax:** `ping <host_or_ip>`
- **Example:** `ping 8.8.8.8`
- **Mechanism:** Sends ICMP ECHO_REQUEST packets and waits for ECHO_REPLY.
- **Output Metrics:**
    - **bytes:** Size of the packet (default 56/64 bytes).
    - **ttl:** Time To Live (hops allowed before discard).
    - **time:** Round trip time in milliseconds.
    - **Summary:** Packet loss percentage and min/avg/max latency stats.
- **Note:** Press `Ctrl+C` to stop the ping process.

### 3. Network Statistics (`netstat`)

`netstat` displays network connections, routing tables, and interface statistics.

- **Syntax:** `netstat [options]`
- **Common Options:**
    - `-a`: Show all sockets (listening and non-listening).
    - `-t`: Display TCP connections.
    - `-u`: Display UDP connections.
    - `-n`: Show numerical addresses instead of hostnames.
    - `-r`: Display routing table.
    - `-s`: Display network statistics (packets sent/received).
- **Output Columns:**
    - **Proto:** Protocol used (TCP/UDP).
    - **Recv-Q / Send-Q:** Data waiting to be processed or sent.
    - **Local Address:** Your IP and port.
    - **Foreign Address:** Remote IP and port.
    - **State:** Connection status (e.g., LISTEN, ESTABLISHED).

### 4. Secure Remote Access (`ssh`)

SSH (Secure Shell) establishes an encrypted connection to a remote machine.

- **Syntax:** `ssh -i <key_file> <username>@<hostname_or_ip>`
- **Example:** `ssh -i my-key.pem ec2-user@1.2.3.4`
- **Use Cases:**
    - Remote server management.
    - Secure file transfer (using `scp`).
    - Executing remote commands.

### 5. File Downloading (`wget`)

`wget` is a non-interactive network downloader supporting HTTP, HTTPS, and FTP.

- **Syntax:** `wget [options] <URL>`
- **Example:** `wget https://example.com/file.tar.gz`
- **Common Options:**
    - `-O <filename>`: Save file with a specific name.
    - `-P <directory>`: Save to a specific directory.
    - `-nc`: Resume a partially downloaded file.
    - `-r`: Recursive download (for mirroring).

### 6. DNS Query (`dig`)

`dig` (Domain Information Groper) is a powerful tool for querying DNS servers.

- **Syntax:** `dig <domain_name>`
- **Example:** `dig google.com`
- **Output Sections:**
    - **Header:** Status of the query (NOERROR).
    - **Question Section:** What was asked (e.g., A record for google.com).
    - **Answer Section:** The IP address returned and its TTL.
    - **Query Time:** How long the lookup took.
    - **Server:** The DNS server that responded.

### 7. Simple DNS Lookup (`host`)

The `host` command performs simple DNS lookups to resolve names to IPs.

- **Syntax:** `host <domain_name>`
- **Example:** `host google.com`
- **Output:** Returns the IP address(es) associated with the domain.

### 8. System Identification (`hostname`)

- **Command:** `hostname`
- **Usage:** Displays the system's current host name.
- **Purpose:** Identifies the machine on a network.

## Important Notes

- **Loopback Interface:** The `lo` interface (127.0.0.1) is critical for internal system communication and testing software without external network access.
- **Ping Behavior:** Unlike Windows, Linux `ping` runs indefinitely. Always remember to terminate it with `Ctrl+C`.
- **Netstat Usage:** `netstat` is invaluable for identifying which ports are open and which applications are listening, acting as a "call history" for your server's network traffic.
- **SSH Security:** SSH uses key-based authentication (PEM files) to ensure only authorized users can access the server, replacing insecure Telnet.
