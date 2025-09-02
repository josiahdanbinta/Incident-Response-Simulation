# 🧯 Incident Report – Phishing Attack Simulation

**Date:** 02 September 2025  
**Prepared by:** Josiah Markus Danbinta  
**Organization:** Cybersecurity Portfolio Lab  
**Incident Type:** Phishing Email Campaign

---

## 1️⃣ Executive Summary
On **02 September 2025**, a **simulated phishing email** was delivered to test the organization’s readiness against social engineering attacks. The phishing campaign was executed in a controlled lab using **GoPhish**, targeting test accounts.

The malicious email contained a **fake Microsoft 365 login page** designed to harvest credentials. Detection was achieved using **Security Onion IDS** and analyzed via **Wireshark** and **TheHive**.

---

## 2️⃣ Incident Timeline

| Time (UTC+1) | Event |
|--------------|-------|
| 09:00 | GoPhish campaign initiated targeting test users. |
| 09:05 | Phishing emails delivered to inboxes. |
| 09:07 | First link click recorded by GoPhish. |
| 09:08 | Security Onion detected suspicious outbound HTTP request to fake login page. |
| 09:12 | Wireshark analysis confirmed data exfiltration attempt. |
| 09:15 | Containment procedures initiated (blocked malicious IP and domain). |
| 09:20 | User awareness notification sent to test recipients. |

---

## 3️⃣ Technical Findings

### Email Header Analysis
- **Sender:** `it-support@fakeoutlook-login.com`
- **SPF Check:** Failed
- **DKIM:** None
- **DMARC:** None

### Indicators of Compromise (IoCs)
| Type | Value |
|------|-------|
| Malicious Domain | `fakeoutlook-login.com` |
| Malicious IP | `185.203.118.45` |
| URL | `http://fakeoutlook-login.com/login` |
| File Hash (Landing Page) | `7a9b1d2d3e92f0564f1e4d5b6e123456` |
