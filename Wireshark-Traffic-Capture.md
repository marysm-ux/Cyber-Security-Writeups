# TryHackMe: Wireshark Traffic Capture Lab

## 🎯 Objective
To install Wireshark and practically capture, filter, and analyze local network traffic.

## 📝 Key Takeaways
*   **Packet Capture:** Wireshark captures live traffic on a selected interface (like Wi-Fi or Ethernet) using the Npcap driver.
*   **ICMP Analysis:** Using the `icmp` filter isolates ping requests and replies, allowing me to identify source/destination IP addresses and verify network connectivity.
*   **DNS Analysis:** Using the `dns` filter reveals how my device queries DNS servers to resolve website names into IP addresses before connecting.
*   **Security Principle:** Ethical practice requires only capturing traffic on your own devices and networks, never on public or unauthorized networks.

## 📸 Proof of Completion

### 1. DNS Query Capture
![Wireshark DNS Capture](images/wireshark-dns-1.png)

### 2. DNS Filter Results
![DNS Filter](images/wireshark-dns-2.png)

### 3. ICMP Filter Results
![ICMP Filter](images/wireshark-icmp.png)

### 4. ICMP Packet Details
![ICMP Details](images/wireshark-icmp-details.png)
