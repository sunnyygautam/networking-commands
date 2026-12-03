# 15 Networking Commands Every IT Pro Should Know

A practical Linux networking troubleshooting runbook organized by diagnostic layer: **connectivity and routing**, **DNS and HTTP resolution**, and **socket, packet, and link diagnostics**.

---

## 1. Connectivity & Routing

| # | Command | What It Checks & When to Use It |
| :--- | :--- | :--- |
| **01** | `ping 1.1.1.1` | Tests basic Layer 3 IP reachability and measures round-trip response times (`RTT`) and packet loss. |
| **02** | `traceroute example.com` | Maps each router hop along the network path to pinpoint where packets drop or stall. |
| **03** | `mtr example.com` | Combines `ping` and `traceroute` into a live continuous view of latency and packet loss per hop. |
| **04** | `ip route` | Displays the kernel IP routing table, active interfaces, and default gateway configuration. |
| **05** | `ip neigh` | Displays the local ARP/NDP neighbor cache mapping IP addresses to MAC addresses on the subnet. |

---

## 2. DNS & Websites

| # | Command | What It Checks & When to Use It |
| :--- | :--- | :--- |
| **06** | `dig example.com` | Queries DNS servers directly and displays full DNS records, TTLs, query time, and authoritative answers. |
| **07** | `nslookup example.com` | Quickly verifies whether a domain name resolves to an IP address using the configured resolver. |
| **08** | `host example.com` | Performs a fast, concise DNS lookup for forward (domain-to-IP) or reverse (IP-to-domain) records. |
| **09** | `curl -I https://example.com` | Sends an HTTP `HEAD` request to inspect response headers, TLS handshakes, and HTTP status codes without downloading the body. |
| **10** | `whois example.com` | Queries domain registration details, registrar info, name servers, and expiration dates. |

---

## 3. Advanced Network Diagnostics

| # | Command | What It Checks & When to Use It |
| :--- | :--- | :--- |
| **11** | `ss -tuln` | Lists all listening TCP (`-t`) and UDP (`-u`) sockets with numeric ports (`-n`) to verify bound services. |
| **12** | `sudo tcpdump -i any -c 20` | Captures and inspects 20 live network packets across all interfaces for deep protocol-level debugging. |
| **13** | `nc -vz example.com 443` | Tests whether a specific remote TCP port is open and reachable (`-v` verbose, `-z` zero-I/O scan). |
| **14** | `ethtool eth0` | Inspects physical Ethernet NIC link status, negotiated speed, and duplex settings. |
| **15** | `iperf3 -c SERVER_IP` | Measures raw end-to-end TCP/UDP network bandwidth and throughput against an `iperf3` server. |

---

## Related Runbooks
* [10 `curl` Commands to Debug APIs & Ingress](https://github.com/sunnyygautam/curl-debug)
* [Daily Git Workflows & Recovery Guide](https://github.com/sunnyygautam/git-commands)
