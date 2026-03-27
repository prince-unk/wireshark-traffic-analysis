## 📌 Project Overview

> Beginner SOC Project | Network Traffic Analysis | Wireshark

This project demonstrates a foundational Security Operations Center (SOC) workflow by analyzing real network traffic using Wireshark.

The objective was to understand how normal network behavior looks, identify unexpected activity, and investigate whether such activity is malicious or benign using behavioral analysis.

The analysis was performed on a controlled dataset generated through safe, non-personal browsing activities. The focus was not just on identifying traffic, but on understanding *why* it occurs.

---

## 🎯 Key Objectives

- Analyze DNS queries and identify indirect domain resolutions  
- Investigate unexpected network requests using contextual correlation  
- Examine TCP connection initiation behavior  
- Understand protocol distribution in real-world traffic  
- Differentiate between normal, indirect, and potentially suspicious activity  

---

## 🧠 Key Takeaway

This project emphasizes that unfamiliar network activity is not inherently malicious. Accurate threat detection requires analyzing behavior, context, and patterns rather than relying solely on domain recognition.

### Evidence

- DNS analysis (see `dns_analysis.png`) showing indirect resolution of `speedtest.net`
- TCP SYN packet (see `tcp_syn_analysis.png`) indicating normal HTTPS connection
- Protocol hierarchy (see `protocol_hierarchy.png`) confirming traffic distribution