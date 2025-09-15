# Exploiting and Securing Broken Authentication

**By Inlighn Tech**  
**Author:** Lokeshwar V 
**Date:** 15-09-2025  

---

## 📌 Objective
The objective of this project was to identify and exploit multiple broken authentication flaws in a deliberately vulnerable web application (DVWA / bWAPP / Juice Shop). After exploitation, appropriate fixes and mitigation strategies were proposed.  

---

## ⚙️ Project Setup
- Vulnerable Applications: DVWA / bWAPP / Juice Shop  
- Tools Used:  
  - Burp Suite  
  - Hydra  
  - curl  
  - MailHog (for password reset testing)  
  - Browser Developer Tools  

---

## 🔍 Tasks Performed

### 1️⃣ Login Brute Force
- **Description:** Login panel accepted unlimited attempts with no lockout or rate limiting.  
- **Exploitation:** Used **Burp Suite Intruder** to brute-force credentials.  
- **Evidence:**  
  - ![Burp Intruder Results](screenshots/1_intruder_test.png)  
- **Mitigation:** Implement account lockout, rate limiting, and CAPTCHA.

---

### 2️⃣ Session Fixation / Hijacking
- **Description:** Session ID was not rotated after login and remained valid after logout. Cookies lacked security flags.  
- **Exploitation:** Captured session cookie and reused it to gain access.  
- **Evidence:**  
  - ![Session Cookie Before/After Login](screenshots/2_cookie_comparison.png)  
  - ![Reused Session Cookie](screenshots/2_reuse_session.png)  
- **Mitigation:** Regenerate session IDs, apply `HttpOnly`, `Secure`, and `SameSite` flags, and invalidate old sessions.

---

### 3️⃣ Broken Authorization via Cookie
- **Description:** Privileges controlled by a client-side cookie (`admin=false`). Modifying it to `admin=true` granted admin access.  
- **Exploitation:** Edited cookie in browser devtools to escalate privileges.  
- **Evidence:**  
  - ![Cookie Modification](screenshots/3_cookie_edit.png)  
- **Mitigation:** Enforce server-side authorization checks, never trust client-side cookies.

---

### 4️⃣ Weak Password Reset Logic
- **Description:** Password reset tokens were predictable and reusable.  
- **Exploitation:** Triggered reset, captured token, reused link multiple times.  
- **Evidence:**  
  - ![Reset Email](screenshots/4_reset_email.png)  
  - ![Second Use of Token](screenshots/4_reset_reuse.png)  
- **Mitigation:** Use secure, random, single-use, and expiring reset tokens.

---

### 5️⃣ Basic HTTP Auth Attack
- **Description:** Endpoints used Basic HTTP Auth without TLS. Credentials were exposed in Base64.  
- **Exploitation:** Intercepted `Authorization: Basic` header and decoded it.  
- **Evidence:**  
  - ![Authorization Header](screenshots/5_basic_auth.png)  
- **Mitigation:** Replace Basic Auth with session/token-based methods, enforce HTTPS with HSTS.

---

## 🛡️ Recommendations (Summary)
- ✅ Enforce rate limiting and account lockouts.  
- ✅ Implement secure session management.  
- ✅ Apply strict server-side authorization checks.  
- ✅ Use cryptographically secure password reset tokens.  
- ✅ Avoid Basic Auth or enforce TLS + stronger authentication mechanisms.  

---

## 📂 Project Deliverables
- **Pentest Report (Word/PDF)**  
- **Screenshots Folder (`/screenshots/`)**  
- **README.md (this file)**  

---

## 📝 Conclusion
The application contained multiple broken authentication vulnerabilities that could lead to account compromise, privilege escalation, and session hijacking. Implementing the proposed mitigations will significantly improve the security posture of the application.  

---

## 👨‍💻 Author
- Name:Lokeshwar V  
- GitHub:  https://github.com/Loke31033
- LinkedIn: https://www.linkedin.com/in/lokeshwar -v-011b20289
