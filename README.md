# DG Interns Hub – Cybersecurity Internship
## Week 7: Burp Suite Web Application Testing & VAPT-Style Reporting

| | |
|---|---|
| **Intern** | Shamal Dere |
| **Student ID** | DG/15/OCT/CYBER/032 |
| **Company** | DG Interns Hub (Cybersecurity Internship) |
| **Report date** | 06-12-2026 |
| **Main tool** | Burp Suite Community Edition |

---

## 1. Week at a glance

This week focused on testing web applications manually with **Burp Suite Community**, supported by the PortSwigger Web Security Academy and TryHackMe.

- Set up Burp as an intercepting proxy (FoxyProxy + Burp CA certificate) and captured HTTP/HTTPS traffic.
- Mapped Juice Shop and TestPHP, then ran directory discovery with ffuf.
- Found and proved **3 vulnerabilities** on Juice Shop with Repeater, and ran an Intruder brute-force on DVWA.
- Solved **6 PortSwigger labs** and completed the TryHackMe **Burp Suite: Repeater** room (100%).
- Wrote theory notes (8 questions, 8 files), an HTTP header/status code cheat sheet, a report and a presentation.

---

## 2. Folder structure

```
DG Interns Hub
└── Week 7
    ├── Notes/            Theory answers, one file per question (Q1–Q8)
    ├── Writeups/         One writeup per PortSwigger lab + TryHackMe room
    ├── Findings/
    │   └── Burp Screenshots/   Proxy, Repeater, Intruder, site map, ffuf output
    ├── VAPT Report/      VAPT-style PDF report + presentation
    ├── Cheat Sheet/      HTTP Header or Status Code - Security Meaning - What to Test
    ├── Week7_Report_Shamal_Dere.pdf     Weekly PDF report
    ├── Week7_Burp_Suite_Presentation.pptx   Weekly presentation
    └── README.md         This file
```

---

## 3. Theory notes (`Notes/`)

| File | Topic |
|---|---|
| Q1_Intercepting_Proxy_and_HTTPS.docx | Intercepting proxy, Burp CA certificate, pointing a browser at 127.0.0.1:8080 |
| Q2_Burp_Modules_and_Community_Limits.docx | Module table and Community Edition limits |
| Q3_HTTP_in_Depth.docx | Methods, status codes (14), headers, cookie flags, CORS, content types |
| Q4_Recon_and_Mapping.docx | Passive vs active recon, robots.txt, sitemap.xml, JS files, parameters |
| Q5_Directory_and_Endpoint_Discovery.docx | Wordlists, SecLists, ffuf vs gobuster vs dirsearch, rate limiting |
| Q6_Intruder_Attack_Types.docx | Sniper, Battering ram, Pitchfork, Cluster bomb with examples |
| Q7_Broken_Access_Control_and_IDOR.docx | Testing IDs/roles/methods, MITRE T1078, detection opportunities |
| Q8_Anatomy_of_a_Professional_Finding.docx | Finding fields, CVSS bands, blank template, worked example |
| Cheat_Sheet_HTTP_Headers_and_Status_Codes.docx | 22-entry cheat sheet (to be placed in `Cheat Sheet/`) |

---

## 4. Hands-on tasks

### 4.1 Setup and interception
- Installed Burp Suite Community and started a temporary project.
- Added a FoxyProxy profile pointing to **127.0.0.1:8080**.
- Downloaded the CA certificate from `http://burp` and imported it into the Windows **Trusted Root Certification Authorities** store.
- Launched Chrome (separate profile) with `--proxy-bypass-list="<-loopback>"` so local targets such as DVWA are proxied.
- Verified HTTPS interception (https://google.com) and captured DVWA `/login.php` requests in HTTP History.

### 4.2 Recon and mapping
| Target | Endpoints seen | Parameters | Stack |
|---|---|---|---|
| OWASP Juice Shop | `/rest/user/login`, `/rest/basket/{id}`, `/rest/products/search`, `/rest/user/whoami`, `/api/Challenges`, `/rest/admin/application-configuration` | `email`, `password`, `q`, `id` | Node.js / Express, Angular front end |
| TestPHP | Browsed lightly, used as ffuf target | – | PHP / Apache |

Cookies on Juice Shop: `language`, `welcomebanner_status`, `cookieconsent_status` (auth token is a JWT in the login response body).

### 4.3 Vulnerabilities confirmed (Juice Shop, local Docker)
| # | Vulnerability | URL / parameter | Payload / method | CVSS v3.1 |
|---|---|---|---|---|
| 1 | SQL Injection – authentication bypass | `/rest/user/login` – `email` | `' OR 1=1--` | 9.8 Critical |
| 2 | IDOR / Broken access control | `/rest/basket/{id}` – `id` | Changed basket ID 1 → 2 | 6.5 Medium |
| 3 | Reflected XSS | `/#/search?q=` – `q` | `<iframe src="javascript:alert('XSS')">` | 6.1 Medium |

**Intruder demonstration (DVWA):** Sniper attack on the password field. All responses were HTTP 200, but `password` returned **4740 bytes** versus about 4702–4703 for the rest, identifying the correct credential by response length.

### 4.4 Directory and endpoint discovery
- **Tool:** ffuf v2.3.0
- **Wordlist:** SecLists `common.txt`
- **Target:** `http://testphp.vulnweb.com/FUZZ` (authorised, light testing)
- **Command:**
  ```
  ffuf.exe -w common.txt -u http://testphp.vulnweb.com/FUZZ -mc 200,301,302,403
  ```
- Results were compared with Burp's Site map for the same host.

---

## 5. PortSwigger Web Security Academy – labs

| Lab | Category | Technique | Status |
|---|---|---|---|
| Unprotected admin functionality | Access control | Admin path disclosed in `robots.txt` | Solved |
| Unprotected admin functionality with unpredictable URL | Access control | Admin path found in client-side JavaScript | Solved |
| Username enumeration via different responses | Authentication | Two-stage Intruder Sniper (response length, then 302) | Solved |
| 2FA simple bypass | Authentication | Skipped the code, opened `/my-account?id=carlos` | Solved |
| File path traversal, simple case | File path traversal | `filename=../../../etc/passwd` | Solved |
| OS command injection, simple case (optional) | OS command injection | `storeId=1\|whoami` | Solved |

## 6. TryHackMe

| Room | Result |
|---|---|
| Burp Suite: Repeater | Completed – 100% |

---

## 7. Tools and targets

| Type | Items |
|---|---|
| Tools | Burp Suite Community (Proxy, Target, Repeater, Intruder, Decoder, Comparer, Logger), FoxyProxy, ffuf, SecLists |
| Practice targets | OWASP Juice Shop (Docker), DVWA (local), TestPHP (light testing only) |
| Platforms | PortSwigger Web Security Academy, TryHackMe |

---

## 8. Key takeaways

- The recurring weakness was **trusting something the client controls**: an unlinked URL, a leaking error message, an object ID, or a session state set too early.
- This matches OWASP Top 10 **A01:2021 Broken Access Control** and **A07:2021 Identification and Authentication Failures**.
- Defence must be enforced **on the server** at every step; obscurity and client-side logic are not security controls.
- A professional finding needs title, CVSS, affected URL/parameter, PoC steps, evidence, impact and remediation.

---

## 9. Submission checklist

| Item | Status |
|---|---|
| Notes (Q1–Q8, separate files) | Done |
| Cheat sheet | Done – move into `Cheat Sheet/` folder |
| Weekly PDF report and presentation | Done – review slide count against the task (8–10 slides requested) |
| Writeups folder (6 labs + TryHackMe) | Add your writeup files |
| Findings / Burp Screenshots folder | Add screenshots |
| VAPT Report (12–15 page PDF + 8–10 slides) | Check page and slide count |
| LinkedIn concept post and weekly post (tag DG Interns Hub) | Update status |
| Optional advanced extension | Optional |
| Google Drive link shared | Add link here: `________________` |

---

## 10. Rules followed

- Only free tools were used.
- Testing was limited to local targets (Juice Shop, DVWA) and authorised public targets (TestPHP, light testing only; PortSwigger labs).
- No deliberately vulnerable system was exposed to the internet.
