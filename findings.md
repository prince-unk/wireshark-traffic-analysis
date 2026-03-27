# Findings: Network Traffic Analysis using Wireshark

---

## 🧪 Traffic Phase Analysis

### Observation
Traffic capture was divided into three phases:
- Initial idle phase
- Active browsing phase
- Final idle phase

### Finding
- Minimal background traffic during idle phases
- Significant increase in DNS queries and TCP connections during browsing
- Traffic reduced again when activity stopped

### Conclusion
Network activity strongly correlates with user behavior. This confirms that most observed traffic was user-driven rather than background or malicious.

---

## 🧪 Case 1: Indirect DNS Resolution (Uninitiated Request)

### Observation
A DNS query for `www.speedtest.net` was observed at approximately 37.57 seconds during traffic capture.

### Question
The domain was not directly accessed by the user. Why did this request occur?

### Action
The timeline of the packet capture was analyzed and correlated with user activity during the session.

### Finding
The DNS query appeared while browsing Wikipedia, indicating that the request was triggered indirectly by the website.

### Conclusion
This was not a user-initiated request. It was an indirect domain resolution caused by external resources loaded by the website. This behavior is expected in modern web environments.

---

## 🧪 Case 2: Connection Initiation Analysis (TCP SYN)

### Observation
A TCP SYN packet was observed initiating a connection to IP address `135.13.168.34` on port `443`.

### Question
Is this connection suspicious or expected?

### Action
The destination port and frequency of connection attempts were analyzed.

### Finding
- Port 443 indicates HTTPS (secure communication)
- Only a single connection attempt was observed
- No unusual repetition or abnormal behavior detected

### Conclusion
This represents normal secure web traffic, likely associated with content delivery or external web services.

---

## 🧪 Protocol Overview Analysis

### Observation
The Protocol Hierarchy statistics were analyzed without any filters applied to ensure full visibility of network traffic.

### Finding
- Majority of traffic was TCP-based
- Significant portion consisted of TLS (encrypted HTTPS traffic)
- DNS traffic was minimal but essential for domain resolution

### Conclusion
The traffic pattern reflects normal secure web browsing behavior, with most communication occurring over encrypted channels.

---

## 🧠 Analyst Insight

- Not all unknown or uninitiated domains indicate malicious activity
- Websites frequently trigger indirect external requests
- Behavioral analysis is more reliable than name-based assumptions
- Correlating traffic with user activity is critical for accurate investigation

---