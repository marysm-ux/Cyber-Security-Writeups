# Network Commands & Common Ports

## 🎯 Objective
To practice essential Windows network troubleshooting commands and memorize common ports used in networking and cybersecurity.

## 💻 Essential Network Commands
*   **`ipconfig /all`**: Displays full network configuration, including IP address, MAC address, default gateway, and DNS servers.
*   **`nslookup google.com`**: Queries DNS to find the IP address associated with a specific domain name.
*   **`tracert google.com`**: Traces the route packets take to a destination, showing every router (hop) along the path.
*   **`netstat -an`**: Shows all active network connections and listening ports on the local machine.
*   **`arp -a`**: Displays the ARP (Address Resolution Protocol) table, mapping local IP addresses to their corresponding MAC addresses.

## 🔌 Common Ports & Services
| Port | Protocol | Service |
| :--- | :--- | :--- |
| **21** | TCP | FTP (File Transfer Protocol) |
| **22** | TCP | SSH (Secure Shell) |
| **23** | TCP | Telnet |
| **25** | TCP | SMTP (Simple Mail Transfer Protocol) |
| **53** | TCP/UDP | DNS (Domain Name System) |
| **80** | TCP | HTTP (Hypertext Transfer Protocol) |
| **443** | TCP | HTTPS (Hypertext Transfer Protocol Secure) |
| **3389** | TCP | RDP (Remote Desktop Protocol) |

## 📝 Key Takeaways
*   I learned how to identify my own device's MAC address and my router's IP address (Default Gateway) using the `ipconfig /all` command.
*   Understanding common ports is critical for security, as attackers often scan for open ports (like 22 for SSH or 3389 for RDP) to find entry points.
*   Commands like `tracert` and `netstat` help in troubleshooting connectivity issues and identifying what services are currently running on a machine.
