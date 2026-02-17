# 🔥 Cyber Security Internship - Task 4

## 📌 Task Title:
Setup and Use a Firewall on Windows/Linux

---

## 🎯 Objective:
The objective of this task was to configure and test basic firewall rules to allow or block network traffic using Windows Defender Firewall.

This task demonstrates basic firewall management and understanding of network traffic filtering.

---

## 🛠 Tool Used:
Windows Defender Firewall with Advanced Security (wf.msc)

---

## 🖥 System Used:
Windows Operating System

---

# 📝 Step-by-Step Implementation

## 1️⃣ Opened Firewall Configuration Tool

- Pressed Windows + R
- Typed: wf.msc
- Opened "Windows Defender Firewall with Advanced Security"

---

## 2️⃣ Reviewed Existing Inbound Rules

- Clicked on "Inbound Rules"
- Observed all active firewall rules
- Captured screenshot of existing rules

---

## 3️⃣ Created a New Firewall Rule to Block Port 23 (Telnet)

- Clicked on "New Rule"
- Selected Rule Type: Port
- Selected Protocol: TCP
- Entered Specific Local Port: 23
- Selected Action: Block the connection
- Applied to: Domain, Private, Public
- Rule Name: Block Telnet Port 23
- Clicked Finish

Screenshot of rule creation attached in repository.

---

## 4️⃣ Tested the Firewall Rule

Opened PowerShell and executed the following command:

Test-NetConnection localhost -Port 23

Result:

TcpTestSucceeded : False

This confirmed that Port 23 was successfully blocked by the firewall.

Screenshot of PowerShell output attached.

---

## 5️⃣ Removed the Test Rule

- Navigated back to Inbound Rules
- Right-clicked on "Block Telnet Port 23"
- Selected Delete
- Confirmed removal

This restored the system to its original configuration.

Final screenshot attached in repository.

---

# 🔐 Key Concepts Covered

- Firewall configuration
- Inbound rule management
- Port-based traffic blocking
- Network traffic filtering
- Testing firewall rules using PowerShell

---

# ✅ Conclusion

In this task, Windows Defender Firewall was configured to block inbound traffic on Port 23 (Telnet). The rule was successfully tested using PowerShell and later removed to restore the system.

This task provided practical understanding of firewall configuration and basic network security management.
