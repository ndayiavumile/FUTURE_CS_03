# FUTURE_CS_03
# 🔌 FUTURE_CS_03 – API Security Risk Analysis Report

**Future Interns | Cyber Security Track | Task 3**

---

## 📋 Overview

This repository contains my completed work for **Task 3** of the Future Interns Cyber Security Internship Programme. The task involved analysing the security posture of three publicly accessible demo REST APIs, identifying common security risks, mapping findings to the OWASP API Security Top 10, and documenting everything in a professional report.

The goal was to approach this the way a real API security analyst would: send requests, observe responses, and identify what a real attacker could exploit — without causing any harm or accessing anything private.

---

## 🌐 APIs Tested

| # | API | Base URL | Type |
|---|---|---|---|
| 1 | JSONPlaceholder | https://jsonplaceholder.typicode.com | Public test REST API |
| 2 | ReqRes | https://reqres.in/api | Demo user management API |
| 3 | httpbin | https://httpbin.org | HTTP request inspection API |

> All APIs tested are public demo/sandbox environments. No real user data, production systems, or private APIs were accessed.

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| **Postman** | Sending and inspecting API requests and responses |
| **Browser DevTools** | Inspecting response headers and network behaviour |
| **curl (Kali Linux)** | Command-line API request testing |
| **OWASP API Security Top 10** | Reference framework for vulnerability classification |

---

## 📊 Findings Summary

| ID | API | Finding | Category | Risk |
|---|---|---|---|---|
| API-001 | JSONPlaceholder | No authentication required | Broken Auth | 🔴 HIGH |
| API-002 | JSONPlaceholder | Mass data exposure on /users | Excess Data Exposure | 🔴 HIGH |
| API-003 | JSONPlaceholder | Unrestricted HTTP methods (DELETE/PUT) | Broken Access Control | 🔴 HIGH |
| API-004 | ReqRes | No rate limiting on login endpoint | Rate Limiting Absent | 🟡 MEDIUM |
| API-005 | ReqRes | Verbose error messages in responses | Information Disclosure | 🟡 MEDIUM |
| API-006 | httpbin | CORS wildcard (*) allows any origin | Misconfigured CORS | 🟡 MEDIUM |
| API-007 | httpbin | Server version disclosed in headers | Server Info Disclosure | 🟡 MEDIUM |
| API-008 | All APIs | No HTTPS enforcement | Transport Security | 🟢 LOW |
| API-009 | ReqRes | JWT token not validated server-side | Broken Auth (BOLA) | 🔴 HIGH |

**Total: 9 findings — 4 High, 4 Medium, 1 Low**

---

## 🗺️ OWASP API Security Top 10 Mapping

| Finding | OWASP Category |
|---|---|
| API-001, API-009 | API1 – Broken Object Level Authorisation |
| API-001 | API2 – Broken Authentication |
| API-002 | API3 – Excessive Data Exposure |
| API-004 | API4 – Lack of Resources & Rate Limiting |
| API-003 | API5 – Broken Function Level Authorisation |
| API-006 | API7 – Security Misconfiguration |
| API-005, API-007 | API8 – Injection / Information Disclosure |

---

## 📁 Repository Structure

```
FUTURE_CS_03/
│
├── README.md                              ← You are here
│
├── report/
│   └── FUTURE_CS_03_API_Security_Report.docx
│
└── evidence/
    ├── jsonplaceholder_no_auth.png        ← Unauthenticated user data response
    ├── jsonplaceholder_delete.png         ← Unrestricted DELETE request
    ├── reqres_no_ratelimit.png            ← Repeated login attempts
    ├── reqres_verbose_errors.png          ← Verbose error message responses
    ├── httpbin_cors_wildcard.png          ← CORS wildcard header
    └── httpbin_server_version.png        ← Server version disclosure
```

---

## 🔍 Key Requests Made

### Unauthenticated Data Access (API-001)
```bash
GET https://jsonplaceholder.typicode.com/users
# Returns full user records with no authentication
```

### Unrestricted DELETE (API-003)
```bash
DELETE https://jsonplaceholder.typicode.com/posts/1
# Returns 200 OK with no credentials required
```

### Rate Limiting Test (API-004)
```bash
POST https://reqres.in/api/login
Body: { "email": "test@test.com", "password": "wrongpassword" }
# Sent 10 times consecutively — no throttling or blocking
```

### CORS Header Check (API-006)
```bash
GET https://httpbin.org/get
# Response: Access-Control-Allow-Origin: *
```

---

## 🏆 Top Recommendations

1. **Always authenticate** — No API endpoint should be publicly accessible without a valid token
2. **Validate object-level access** — Users must only access resources they own
3. **Rate limit everything** — Especially login, registration, and password reset endpoints
4. **Filter responses** — Only return the fields the client actually needs
5. **Fix CORS** — Replace wildcard (*) with an explicit list of trusted origins
6. **Hide server info** — Never expose software version in response headers

---

## ⚠️ Ethics Statement

- ✅ Only public demo and sandbox APIs were tested
- ✅ No real user data was accessed or stored
- ✅ No systems were modified or harmed
- ✅ All testing was passive and observational
- ✅ No private or production APIs were accessed

---

## 👤 About

**Intern:** Aphelele
**Track:** Cyber Security
**Programme:** Future Interns Internship 2026
**Task:** Task 3 – API Security Risk Analysis
**Repository:** FUTURE_CS_03

---

*Prepared as part of the Future Interns Cyber Security Internship Programme. All testing conducted against public demo APIs for educational purposes only.*
