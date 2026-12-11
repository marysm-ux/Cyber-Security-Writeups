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

https://github.com/marysm-ux/Cyber-Security-Writeups/blob/main/images/wireshark-dns%202026-12-11%2007-05-40.png

### 2. DNS Filter Results

https://github.com/marysm-ux/Cyber-Security-Writeups/blob/main/images/wireshark-dns%20%202026-12-11%2007-05-58.png


### 3. ICMP Filter Results

https://github.com/marysm-ux/Cyber-Security-Writeups/blob/main/images/wireshark-icmp%202026-12-11%2007-00-59.png

### 4. ICMP Packet Details

https://github.com/marysm-ux/Cyber-Security-Writeups/blob/main/images/wireshark-icmp-details%202026-12-11%2007-00-47.png
