# Day 1 - Networking Basics

## Concepts Learned
- IP Address, Subnet Mask, Default Gateway
- TCP vs UDP
- Ports and Protocols
- LAN vs WAN

## Wireshark Lab
- Captured network traffic for 3 minutes while browsing
- Observed TCP packets (HTTP, HTTPS) and UDP packets (DNS, DHCP)
- Example packet: Source IP: 192.168.1.10, Dest IP: 8.8.8.8, Protocol: UDP, Port: 53

## Notes / Observations
- TCP ensures reliable delivery; UDP is faster but no delivery guarantee
- Ports help identify services on a host

## Interpretation of Results

### Hop 1
- **10.2.0.1** → My local gateway (private IP).

### Hops 2–4: CDN77 Network
- Traffic is routing through **CDN77** nodes.
- These IPs belong to **Tokyo (tyo) CDN nodes**.
- CDN77 helps route traffic quickly across regions.

### Hops 5–7: Google Backbone
- Traffic moves into the **Google backbone network**.
- Final destination: **142.250.196.142**, a Google server.

### Observations
- Route shows I am being routed through **Japan CDN infrastructure**.
- Latency is ~300–400 ms per hop (normal for international routing).
- Traceroute helps visualize the full path packets take to a remote host.

- Netstat Active Connections

## Command Used

## Output Analysis

### TCP (Connection-oriented)
- **0.0.0.0:445 / 139** → SMB file sharing, listening on all interfaces
- **tcp6 :::1716 / :::6566** → Some local IPv6 services listening
- **State: LISTEN** → Waiting for incoming TCP connections

### UDP (Connectionless)
- **224.0.0.251:5353 / :::5353** → mDNS, used for local network name resolution
- **0.0.0.0:137 / 138** → NetBIOS services for LAN discovery
- UDP has no state; just waiting for incoming packets

## Observations
- Local machine is actively listening on common file-sharing ports.
- Multiple UDP services handle local network discovery and DNS.
- Shows how TCP and UDP behave differently on the system.
# Day 1 - Nmap Scan Analysis

## Command Used

## Results Summary
- Host is up with very low latency (0.000096s).
- 997 ports are closed.
- 3 ports are open.

## Open Ports Identified

### 1. 139/tcp — netbios-ssn
- NetBIOS Session Service.
- Used for LAN file/printer sharing.
- Matches the netstat output.

### 2. 445/tcp — microsoft-ds
- SMB (Server Message Block) service.
- Used for Windows/Linux network file sharing.
- Security: should never be exposed to the internet.

### 3. 6566/tcp — sane-port
- SANE (Scanner Access Now Easy) service.
- Used by KDE/GNOME for scanner discovery.
- Seen as a listening port in earlier netstat.

## Observations
- All Nmap results match the ports shown by netstat.
- System has SMB services running on ports 139 and 445.
- Services are only accessible within the local network.
## Nmap Version Scan (-sV)

### Command Used

### Results
| Port | State | Service | Version | Notes |
|------|-------|---------|---------|-------|
| 139/tcp | open | netbios-ssn | Samba smbd 4 | LAN file/printer sharing |
| 445/tcp | open | netbios-ssn | Samba smbd 4 | SMB service |
| 6566/tcp | open | tcpwrapped | — | Likely SANE scanner service |

### Observations
- Ports 139 and 445 are active Samba services, match netstat output.
- Port 6566 is tcpwrapped; service is running but version not detectable.
- Most other ports (997) are closed — minimal exposure.
- Using `-sV` gives insight into what services are actually running on open ports.

