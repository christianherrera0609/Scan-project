# FINAL REPORT
================================

In my Localhost I found the HTTP port (80 port) and the SSH port (22 port) open, which could be vulnerable to attacks. If a password is entered on a website using HTTP, it could be seen by an attacker using wireshark. I also did not expect to find unrequested traffic in tcpdump and wireshark, which are downloads and requests happening in the background.

The method and status code are now clear to me and I can see them in the traffic captured by wireshark or tcpdump. In practice, DNS is seen in different steps, showing direction, request and response, asking for IP Addresses. On the other hand, the flags are important (using tcpdump) because they reflect the handshake between client and server: SYN, SYN-ACK, ACK. 

In my localhost the main problem is HTTP port open, but easily fixed by using HTTPS or a firewall. 

I want to go deeper into Nmap and Wireshark, understanding responses. I also want to learn about network vulnerabilities, how they can be identified and how they can be protected. My next step is to give a name to every attack and its corresponding vulnerability.

