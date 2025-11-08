# web-application-security-assessment-report-task-3

# 🛡️ Task 3 — Web Application Security Assessment  
**Internship:** ApexPlanet — Cybersecurity & Ethical Hacking  
**Intern Name:** Dhonthula Sairam  
**Intern id** : APSPL2519205


**Task Duration:** Phase 3 — Web Application Security  
**Project Title:** Vulnerability Assessment and Exploitation on DVWA (Damn Vulnerable Web Application)

---

## 📘 Overview

This task focuses on **Web Application Security**, emphasizing the **OWASP Top 10** vulnerabilities and their mitigation techniques.  
The practical work was conducted on **DVWA (Damn Vulnerable Web Application)** hosted locally in a controlled lab environment using **Kali Linux**.

The goal was to understand how common web vulnerabilities are discovered, exploited, and then secured through coding best practices and proper configuration.

---

## 🎯 Objectives

- To perform **vulnerability analysis** on DVWA using manual and automated methods.  
- To understand **OWASP Top 10 web vulnerabilities** (SQL Injection, XSS, CSRF, File Inclusion, etc.).  
- To apply **secure coding principles** to prevent attacks.  
- To use tools like **Burp Suite**, **Nmap**, and **OWASP ZAP** for testing and validation.  
- To prepare a professional assessment report documenting findings and mitigations.

---

## ⚙️ Lab Environment Setup

| Component | Description |
|------------|-------------|
| **Host Machine** | Windows 10 (VirtualBox) |
| **Attacker Machine** | Kali Linux (2024.x) |
| **Target Machine** | DVWA on Apache (Metasploitable or Ubuntu VM) |
| **Network Type** | Host-Only Adapter |
| **Tools Used** | Burp Suite, OWASP ZAP, Nmap, Nikto, Firefox DevTools |

---

## 🧠 Concepts Covered

- OWASP Top 10 Web Vulnerabilities  
- Input Validation & Sanitization  
- Authentication & Session Management  
- Secure Coding Practices  
- Web Server Hardening  
- Logging & Monitoring  

---

## 🧩 Vulnerabilities Tested & Findings

### 1️⃣ **SQL Injection (SQLi)**
- **Description:** Unsanitized user inputs allowed direct SQL query manipulation.  
- **Impact:** Attackers could extract user credentials.  
- **Mitigation:** Use parameterized queries (prepared statements) and strict input validation.

### 2️⃣ **Cross-Site Scripting (XSS)**
- **Description:** JavaScript injected into input fields executed on the client browser.  
- **Types:** Reflected & Stored XSS.  
- **Mitigation:** Encode output, sanitize input, and apply Content Security Policy (CSP).

### 3️⃣ **Cross-Site Request Forgery (CSRF)**
- **Description:** Malicious sites triggered actions on authenticated sessions.  
- **Impact:** Account takeover and unauthorized actions.  
- **Mitigation:** Implement CSRF tokens and same-site cookie policies.

### 4️⃣ **File Inclusion (LFI/RFI)**
- **Description:** The application included local or remote files based on user input.  
- **Impact:** Potential Remote Code Execution (RCE).  
- **Mitigation:** Validate and whitelist file paths; disable remote inclusion.

### 5️⃣ **Command Injection**
- **Description:** System commands executed directly from web inputs.  
- **Mitigation:** Escape shell commands and avoid `exec()` functions in web apps.

---

## 🔬 Tools Used

| Tool | Purpose |
|------|----------|
| **Burp Suite** | Intercepting HTTP requests and modifying payloads |
| **OWASP ZAP** | Automated vulnerability scanning |
| **Nmap** | Port scanning and service enumeration |
| **Nikto** | Web server vulnerability scanner |
| **Firefox DevTools** | Inspecting DOM & input behaviors |

---

## 📊 Sample Results

| Vulnerability | Tool Used | Risk Level | Status | Mitigation |
|----------------|-----------|-------------|----------|-------------|
| SQL Injection | Manual + Burp | High | Verified | Parameterized Queries |
| XSS | Burp Suite | High | Verified | Input/Output Encoding |
| CSRF | Manual | Medium | Verified | Token-based Protection |
| File Inclusion | Manual | High | Verified | Whitelisting, Disable RFI |
| Security Headers Missing | OWASP ZAP | Medium | Verified | Add X-Frame, CSP headers |

---

## 🔐 Secure Coding & Mitigation Steps
- Input Validation using Regular Expressions.  
- Parameterized SQL Queries with `mysqli_prepare()`.  
- Output Encoding using `htmlspecialchars()`.  
- Session Expiration & Token-based CSRF protection.  
- Added Security Headers in Apache config:  
  ```apache
  Header set X-Frame-Options "DENY"
  Header set X-Content-Type-Options "nosniff"
  Header set Content-Security-Policy "default-src 'self'"
