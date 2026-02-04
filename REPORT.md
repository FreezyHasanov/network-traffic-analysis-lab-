# Network Traffic Analysis Report

## 1. ICMP Analysis
- Generated ICMP traffic using `ping`
- Observed Echo Request and Echo Reply packets
- Verified reachability and latency

## 2. DNS Analysis
- Used `nslookup google.com`
- Observed DNS query and response over UDP port 53
- Confirmed successful name resolution to IP address

## 3. TCP 3-Way Handshake
- Observed SYN → SYN/ACK → ACK sequence
- Verified connection establishment before data transfer
- Confirmed destination ports (80, 443, 22)

## 4. HTTP Traffic Analysis
- Accessed Ubuntu-hosted nginx web page
- Observed cleartext HTTP GET request
- Verified that content is visible in packets

## 5. HTTPS Traffic Analysis
- Accessed https://example.com
- Observed TLS handshake
- Application data was encrypted and unreadable

## Conclusion
This lab demonstrates the ability to generate, capture, and analyze
common network protocols and understand normal network behavior,
which is critical for security monitoring and incident response.
