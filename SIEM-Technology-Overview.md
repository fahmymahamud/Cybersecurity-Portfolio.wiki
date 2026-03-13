# 🛡️ SIEM Technology Overview

---

## 📖 What is SIEM?
**Security Information and Event Management (SIEM)** tools collect and analyze log data from across an organization.  
They help security teams monitor activity, detect suspicious events, and respond to incidents more effectively.

---

## ✅ Advantages of SIEM
- **Access to event data**: Collects logs from many devices and systems in one place.  
- **Monitoring & alerts**: Continuously watches for unusual activity and sends alerts.  
- **Log storage**: Keeps historical data for investigations and compliance.  

---

## 🔄 The SIEM Process
SIEM works in three main steps:

1. **Collect & Aggregate Data**  
   - Gathers logs from sources like firewalls, servers, and routers.  
   - Aggregates them into one central location.  
   - Example log:  
     ```
     April 3 11:01:21 server sshd[1088]: Failed password for user nuhara from 218.124.14.105 port 5023
     ```
   - Parsed format makes it easier to read:  
     - host = server  
     - process = sshd  
     - source_user = nuhara  
     - source_ip = 218.124.14.105  
     - source_port = 5023  

2. **Normalize Data**  
   - Converts logs from different formats into a standard structure.  
   - Makes searching and analysis easier.  

3. **Analyze Data**  
   - Applies detection rules to identify suspicious activity.  
   - Sends alerts when rules are matched.  
   - Uses **correlation** to connect multiple events and spot attack patterns.  

---

## 🛠️ Common SIEM Tools
- AlienVault® OSSIM™  
- Chronicle  
- Elastic  
- Exabeam  
- IBM QRadar®  
- LogRhythm  
- Splunk  

---

## 📌 Key Takeaways
- SIEM tools **collect, normalize, and analyze** massive amounts of log data.  
- They give security teams visibility into network activity.  
- SIEM helps detect threats faster, investigate incidents, and improve overall security posture.  
