# 🛡️ DVWA Security Assessment -- Web Application Testing Lab

## 📌 Overview

This project documents a structured security assessment of **Damn
Vulnerable Web Application (DVWA)** performed in a controlled lab
environment.\
The objective was to simulate a real-world junior penetration testing
engagement across multiple security levels (Low → Medium → High).

The focus was not only exploitation, but also: - Understanding root
causes - Comparing defensive implementations - Practicing professional
reporting - Thinking like both attacker and defender

------------------------------------------------------------------------

## 🔍 Scope

-   **Target:** DVWA (OWASP Broken Web Applications VM)
-   **Environment:** Isolated VirtualBox lab
-   **Testing Methodology:** Black-box web application testing
-   **Security Levels Tested:** Low, Medium, High

------------------------------------------------------------------------

## 🧪 Vulnerabilities Assessed

### 1️⃣ SQL Injection (Classic & Blind)

-   Enumerated database structure
-   Extracted user records
-   Retrieved and cracked password hashes
-   Demonstrated numeric-based blind SQL injection
-   Observed proper mitigation at High (type enforcement /
    parameterization)

------------------------------------------------------------------------

### 2️⃣ Command Injection (RCE)

-   Confirmed OS-level command execution
-   Identified execution context (`www-data`)
-   Enumerated web directories
-   Retrieved sensitive configuration file
-   Demonstrated server-side impact

------------------------------------------------------------------------

### 3️⃣ File Upload RCE

-   Uploaded executable PHP file at Low
-   Confirmed server-side execution
-   Demonstrated persistent remote code execution
-   Observed secure validation behavior at High

------------------------------------------------------------------------

### 4️⃣ Local File Inclusion (LFI)

-   Successfully performed directory traversal at Medium
-   Included arbitrary local file via `../`
-   Confirmed mitigation at High (traversal blocked / whitelist
    behavior)

------------------------------------------------------------------------

### 5️⃣ Reflected XSS

-   Confirmed unsafe HTML rendering
-   Bypassed `<script>` filtering via event handler payload
-   Demonstrated JavaScript execution in browser context

------------------------------------------------------------------------

### 6️⃣ CSRF

-   Identified password change via GET request
-   No CSRF token present
-   Demonstrated insecure design
-   Proposed secure redesign (POST + CSRF token + reauthentication)

------------------------------------------------------------------------

### 7️⃣ Brute Force

-   Observed unlimited login attempts
-   No lockout or rate limiting
-   Credentials transmitted via GET
-   Identified lack of anti-automation controls

------------------------------------------------------------------------

### 8️⃣ Insecure CAPTCHA

-   Compared Low vs High implementations
-   Observed lack of server-side CAPTCHA enforcement in POST body
-   Identified reliance on client-side logic as insecure design

------------------------------------------------------------------------

## 🧠 Key Security Lessons

-   Input filtering is not security --- validation and parameterization
    are required.
-   Client-side controls cannot be trusted.
-   Whitelisting \> blacklisting.
-   Security must be enforced server-side.
-   Proper architecture prevents entire vulnerability classes.
-   Visual protections (like CAPTCHA UI) do not guarantee backend
    enforcement.
-   Defense-in-depth (rate limiting, logging, MFA) is critical in
    real-world systems.

------------------------------------------------------------------------

## 📄 Reporting Practice

A structured professional penetration test report was created
documenting:

-   Executive Summary
-   Methodology
-   Evidence & Proof-of-Concept
-   Risk Ratings
-   Remediation Recommendations

This lab emphasized not only exploitation, but professional
communication and structured documentation.

------------------------------------------------------------------------

## 🎯 Next Goals

-   Improve Burp Suite proficiency
-   Practice Active Directory exploitation
-   Continue HackTheBox / TryHackMe labs
-   Refine reporting structure for job readiness
-   Work toward OSCP-style assessment workflow

------------------------------------------------------------------------

## ⚠️ Disclaimer

All testing was conducted in a controlled lab environment for
educational purposes only.
