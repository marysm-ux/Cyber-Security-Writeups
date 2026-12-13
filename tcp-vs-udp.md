# TCP vs. UDP

## 🎯 Objective
To understand the differences between Transmission Control Protocol (TCP) and User Datagram Protocol (UDP), and how attackers exploit their mechanisms.

## 📝 Key Takeaways
*   **What is TCP?** TCP (Transmission Control Protocol) is a connection-oriented protocol. It is called **reliable** because it uses a "three-way handshake" to establish a connection, ensures packets arrive in the correct order, and requests retransmission of any lost data.
*   **What is UDP?** UDP (User Datagram Protocol) is a connectionless protocol. It is **faster** than TCP because it does not wait for acknowledgments, retransmit lost packets, or guarantee order. It simply "fires and forgets" data.
*   **Examples of TCP:** Web browsing (HTTP/HTTPS) and Email (SMTP/IMAP) require all data to arrive perfectly, so they use TCP.
*   **Examples of UDP:** Video calls (VoIP) and DNS queries use UDP. A dropped frame in a video call is better than a laggy, buffered call, and DNS needs to be lightning-fast.
*   **Security Abuse (SYN Flood):** Attackers abuse the TCP handshake using a **SYN flood** attack. The attacker sends thousands of SYN requests but never completes the final ACK step. This exhausts the server's resources, causing a Denial of Service (DoS) for legitimate users.

## 📊 Comparison Table
| Feature | TCP | UDP |
| :--- | :--- | :--- |
| **Connection** | Connection-oriented (Handshake) | Connectionless |
| **Reliability** | High (Guarantees delivery & order) | Low (No guarantee) |
| **Speed** | Slower (Due to checks) | Faster (No checks) |
| **Use Cases** | Web, Email, File Transfer | Video streaming, Gaming, DNS |

## 🖼️ Diagram
*(If you have a diagram image, upload it to your `images` folder and link it here using: `![TCP vs UDP](images/your-diagram-name.png)`)*
