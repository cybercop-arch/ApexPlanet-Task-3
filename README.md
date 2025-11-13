# Web Application Security — Training Repo

This repository contains notes, PoCs, mitigation guides and deliverables for the **Web Application Security** practical tasks (SQLi, XSS, CSRF, File Inclusion, Burp Suite, Web Security Headers).

**Objective:** Identify and exploit OWASP Top 10 vulnerabilities in a controlled lab environment (DVWA / Metasploitable / Lab VM) and document findings and fixes.

**Structure**
- `01_SQLi/` — SQL Injection notes & PoCs
- `02_XSS/` — Stored & Reflected XSS examples and mitigation notes
- `03_CSRF/` — CSRF PoC and token-based protection demonstration
- `04_File_Inclusion/` — LFI & RFI notes and safe configs
- `05_Burp/` — Burp Suite workflows (intercept, Intruder)
- `06_Headers/` — Security headers checklist & sample Apache config
- `deliverables/` — Security testing report template, mitigation notes, and video script

> **Ethics & Scope:** This repo is for learning and authorized testing only. Do not use these techniques against systems you don't own or have explicit permission to test.

### Quick steps to create a GitHub repo and push
```bash
# on your machine
git init
git add .
git commit -m "Initial commit: webappsec training repo"
# create repo on GitHub (use the UI or gh cli)
# then push
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

