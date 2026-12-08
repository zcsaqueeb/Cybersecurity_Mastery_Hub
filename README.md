<div align="center">

# 🛡️ CyberMastery.hub — Cybersecurity Mastery Hub

### From first login to defending nations.

A single-file, comic-style interactive roadmap that takes you from **beginner to master** in cybersecurity: four phases, a full checklist syllabus, 21 certifications compared, 130+ verified sources, and a built-in chat helper.

![Type](https://img.shields.io/badge/type-static%20HTML-FFD23F?style=for-the-badge&labelColor=111)
![Dependencies](https://img.shields.io/badge/dependencies-none-2A55F0?style=for-the-badge&labelColor=111)
![Tracking](https://img.shields.io/badge/tracking-zero-D1202F?style=for-the-badge&labelColor=111)
![Cost](https://img.shields.io/badge/cost%20to%20start-%240-3DDC84?style=for-the-badge&labelColor=111)

![Home](screenshots/01-home.png)

</div>

---

## 📑 Table of Contents

1. [Overview](#-overview)
2. [Quick Start](#-quick-start)
3. [Features](#-features)
4. [Screenshots](#-screenshots)
5. [The Learning Path](#-the-learning-path-4-phases)
6. [Certification Roadmap](#-certification-roadmap)
7. [Syllabus Checklist](#-syllabus-checklist)
8. [Learning Library](#-learning-library)
9. [Security Design](#-security-design-of-the-page)
10. [Tech Stack](#-tech-stack)
11. [Project Structure](#-project-structure)
12. [Customization](#-customization)
13. [Browser Support & Accessibility](#-browser-support--accessibility)
14. [Legal & Ethics](#-legal--ethics)

---

## 🎯 Overview

**Cybersecurity Mastery Hub** is a static, read-only information site built as one self-contained HTML file. It answers the question *"Where do I start, and what comes next?"* with a clear, ordered path and a reference library you can return to.

| | |
|---|---|
| **Learning phases** | 4 (Foundations → Core → Advanced → Master) |
| **Certifications compared** | 21 |
| **Verified sources** | 130+ (free, paid, video, course, interactive lab) |
| **Tools indexed** | 113 (A–Z) |
| **Minimum cost to start** | $0 |
| **Backend / database / accounts** | None |

> **New here?** Phase 1 is the only correct starting point — each phase builds on the one before it.

---

## 🚀 Quick Start

No install, no build step.

```bash
# 1. Unzip the package
unzip Cybersecurity_Mastery_Hub.zip
cd Cybersecurity_Mastery_Hub

# 2. Open it
open index.html            # macOS
xdg-open index.html        # Linux
start index.html           # Windows
```

**Or serve it locally:**

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

**Deploy anywhere static:** GitHub Pages, Netlify, Cloudflare Pages, Vercel, S3 — just upload `index.html`.

> ⚠️ JavaScript must be enabled; the guide, library, chat and syllabus are rendered by it. Fonts load from Google Fonts when online and fall back to system fonts offline.

---

## ✨ Features

| Feature | What it does |
|---|---|
| 🧭 **"Find my path" guide** | A 1-minute questionnaire that recommends a starting point, picks, and certifications. |
| 🗺️ **4-phase roadmap** | Each phase lists topics, hand-picked sources and an exit test ("you're ready when…"). |
| ✅ **Full syllabus checklist** | Skills, tools, projects and exit tests per phase. Tick items as you learn; progress shows as a percentage with a Reset button. |
| 🎓 **Certification table** | 21 certs with level, focus, cost and free-prep links. |
| 📚 **Learning library** | Free courses, paid courses and communities in one place, filterable by Free / Paid / Video / Course / Interactive Lab. |
| 🔎 **Searchable sources table** | 60+ sources searchable and filterable. |
| 🛠️ **Tool index** | 113 tools A–Z, plus 25 extra free learning resources. |
| 💬 **Cyber Buddy chat** | Built-in assistant for quick questions about the roadmap. |
| 📱 **Responsive** | Sticky navigation, scroll-spy, phase switcher, back-to-top button, mobile layout. |
| ♿ **Accessible** | Skip link, focus outlines, reduced-motion support, semantic structure. |
| 🔒 **Hardened** | Strict CSP, no tracking, `textContent`-only rendering. |

---

## 📸 Screenshots

### Home
![Home](screenshots/01-home.png)

### "Find my path" guide
![Guide](screenshots/02-guide-finder.png)

### Roadmap — four phases
![Roadmap](screenshots/03-roadmap-phases.png)

### Full syllabus checklist
![Syllabus](screenshots/04-syllabus-checklist.png)

### Certification roadmap
![Certifications](screenshots/05-certifications.png)

### Learning library & sources
![Sources](screenshots/06-sources-library.png)

### Page security
![Security](screenshots/07-page-security.png)

### Mobile view
<img src="screenshots/08-mobile.png" alt="Mobile view" width="300">

### Full page (one image)
<details>
<summary>Click to expand</summary>

![Full page](screenshots/00-full-page.png)

</details>

---

## 🗺️ The Learning Path (4 Phases)

Do **one phase at a time**. Every phase has topics, sources and an exit test.

### 01 · Foundations — *Beginner · 3–6 months*
Build the base everything else stands on. Networking, Linux and scripting are the real skill.

| Topic | Covers |
|---|---|
| **Networking Fundamentals** | OSI & TCP/IP, subnetting, DNS, HTTP/HTTPS, packet analysis with Wireshark |
| **Linux & Command Line** | Kali setup, permissions, processes, shell scripting |
| **Python for Security** | Automating recon, writing a port scanner, parsing data |
| **Core Security Concepts** | CIA triad, AAA, defense in depth, Zero Trust, CVE/CVSS |

✅ **Ready when:** you can submit and explain a web request end to end; you can read, write and automate on Linux.

### 02 · Core Offensive & Defensive Skills — *Intermediate · 4–6 months*
Become a capable practitioner: find real vulnerabilities *and* detect intrusions.

| Topic | Covers |
|---|---|
| **Ethical Hacking Methodology** | Recon → Scanning → Exploitation → Post-Exploitation → Reporting |
| **Web App Security (OWASP Top 10)** | Injection, broken auth, SSRF, misconfiguration in free labs |
| **Network Penetration Testing** | Nmap mastery, password attacks, SMB exploitation, wireless with aircrack-ng |
| **SIEM, SOC & Blue Team** | Splunk, Elastic SIEM, Suricata IDS, MITRE ATT&CK |

✅ **Ready when:** you can root an easy box and write a pentest report.

### 03 · Advanced Specializations — *Advanced · 6–9 months*
Pick a lane and go deep.

| Track | Covers |
|---|---|
| **Exploit Development** | Buffer overflows, ROP chains, ASLR/DEP bypass with GDB, pwndbg, pwntools |
| **Reverse Engineering** | Ghidra, x64dbg, assembly, malware deobfuscation |
| **Red Team & Active Directory** | C2 frameworks, Kerberoasting, BloodHound, OPSEC & evasion |
| **Cloud Security** | AWS/Azure/GCP misconfigurations, IAM abuse, container & Kubernetes attack surfaces |

✅ **Ready when:** you can pass an OSCP-level practical exam.

### 04 · Master Level — *Expert · 6–12+ months*
Research, lead and shape the field.

| Topic | Covers |
|---|---|
| **Zero-Day & Vulnerability Research** | Fuzzing with AFL++, code auditing, browser & kernel exploitation, responsible disclosure |
| **Cyber Threat Intelligence** | APT profiling, Diamond Model, STIX/TAXII, threat hunting |
| **Security Architecture** | Zero Trust design, NIST CSF, DevSecOps, program-level risk management |
| **APT Hunting** | Nation-state TTPs, deception technology, advanced YARA/Sigma authorship |

✅ **Ready when:** you have public work — a CVE, a tool, or a talk.

---

## 🎓 Certification Roadmap

Real exam names and costs, in the order most practitioners take them. This is **reference material, not a fifth phase** — most people start looking at it around Phase 2.

| Level | Certification | Focus | Cost | Free prep |
|---|---|---|---|---|
| Beginner | CompTIA Network+ | Networking foundations | $338 | professormesser.com |
| Beginner | CompTIA Security+ | Entry-level security, recognized by U.S. DoD | $392 | professormesser.com |
| Beginner | Google Cybersecurity Certificate | Coursera intro, good Security+ prep | Free–$49/mo | coursera.org |
| Beginner | eJPT (INE) | Junior pentester practical exam | See official site | — |
| Intermediate | OSCP (PEN-200) | Gold-standard practical offensive exam | $1,749 | offsec.com / TryHackMe |
| Intermediate | CEH (EC-Council) | Compliance-oriented ethical hacking | $1,199 | eccouncil.org |
| Intermediate | CompTIA CySA+ | Blue-team / SOC analyst | $392 | professormesser.com |
| Intermediate | PNPT (TCM Security) | Practical pentest with AD and live report debrief | See official site | — |
| Intermediate | CRTP (Altered Security) | Hands-on Active Directory attack & defense | See official site | — |
| Intermediate | BSCP (PortSwigger) | Burp Suite web security practical | See official site | — |
| Intermediate | GPEN (GIAC) | Penetration testing methodology | See official site | — |
| Intermediate | GCIH (GIAC) | Incident handling | See official site | — |
| Advanced | OSEP | Advanced evasion & AD attack paths | $1,749 | offsec.com |
| Advanced | CRTO — Red Team Operator | Cobalt Strike-based red teaming | ~$400 | zeropointsecurity.co.uk |
| Advanced | AWS Security – Specialty | Cloud security (vendor-official) | $300 | aws.amazon.com |
| Advanced | AZ-500 Azure Security Engineer | Azure security controls | See official site | — |
| Master | CISSP | Leadership & architecture, 5 yrs experience | $749 | isc2.org (free self-study) |
| Master | GREM | Malware reverse engineering (SANS/GIAC) | $7,000+ | giac.org |
| Master | OSEE | OffSec's top exploit-development cert | $1,749 | offsec.com |
| Master | CISM (ISACA) | Security management, governance, risk | See official site | — |
| Master | CCSP (ISC2) | Cloud security architecture | See official site | — |

> 💡 Prices change. Always confirm on the vendor's official site before paying.

---

## ✅ Syllabus Checklist

The "Noob to Master" syllabus covers, per phase, **skills, tools, projects and exit tests**. Phase 1, for example, includes:

- Computers & OS · Networking · Linux mastery · Scripting · Security concepts · Home lab & habits
- **Build these** (projects) and **You are ready when** (exit test)

Shared sections across all phases: **Daily habits · Law and ethics · Career tracks · All tools A–Z (113) · More free learning resources (25)**.

Progress is shown as a live percentage. State lives **in memory only** — it resets when you close the tab (by design, see [Security](#-security-design-of-the-page)).

---

## 📚 Learning Library

- **Free** courses, **Paid** courses and **Communities**, together in one place
- Filters: Free · Paid · Video · Course · Interactive Lab
- Highlights include PortSwigger Web Security Academy, TryHackMe, Hack The Box, Professor Messer, TCM Security, OffSec, SANS, MITRE ATT&CK resources, OWASP, and more
- Video and course links open **live searches**, so you land on current, working content

---

## 🔒 Security Design of the Page

Honest answer to *"Is this page unhackable?"* — **no system is**, but this page removes the common ways in:

| Layer | What it does |
|---|---|
| **No attack surface** | No server code, database, form submission or accounts |
| **Strict CSP** | Blocks foreign scripts, `eval()`, and framing (clickjacking defense); `connect-src 'none'` |
| **Zero third-party JS** | No analytics, ads, trackers or CDNs for logic. Only outbound requests are fonts and links you click |
| **Sanitized rendering** | Dynamic content inserted via `textContent`, never raw HTML (XSS defense) |
| **No persistent storage** | No cookies or `localStorage`; filters and checklist ticks are in memory only |
| **Safe outbound links** | All external links use `rel="noopener noreferrer"` |
| **Referrer policy** | `no-referrer` |

```html
<meta http-equiv="Content-Security-Policy"
      content="default-src 'self'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
               font-src https://fonts.gstatic.com; img-src 'self' data:;
               script-src 'self' 'unsafe-inline'; connect-src 'none'; object-src 'none';
               base-uri 'none'; frame-ancestors 'none'; form-action 'none';">
```

> Security is layers — each one removes another way in. That's the "Defense in Depth" lesson from Phase 1.

---

## 🧰 Tech Stack

| Area | Detail |
|---|---|
| Markup / Style / Logic | Vanilla HTML5, CSS3 (custom properties), JavaScript (ES6, IIFE, strict mode) |
| Fonts | **Bangers** (display), **Comic Neue** (body), **JetBrains Mono** (code) via Google Fonts |
| Design language | Comic-book style: halftone dots, sunburst, hard 5px offset shadows, thick black borders |
| Palette | Cream `#FFF4D1` · Yellow `#FFD23F` · Red `#D1202F` · Blue `#2A55F0` · Ink `#111111` |
| Frameworks / build tools | None |
| File size | ~262 KB (single file) |

---

## 📁 Project Structure

```
Cybersecurity_Mastery_Hub/
├── index.html          # The entire site (HTML + CSS + JS + data)
├── README.md           # This file
└── screenshots/
    ├── 00-full-page.png
    ├── 01-home.png
    ├── 02-guide-finder.png
    ├── 03-roadmap-phases.png
    ├── 04-syllabus-checklist.png
    ├── 05-certifications.png
    ├── 06-sources-library.png
    ├── 07-page-security.png
    └── 08-mobile.png
```

Inside `index.html`, the data is embedded as JavaScript objects (`CYBERGUIDE_SOURCES`, `CYBERGUIDE_CERTS`, `CYBERGUIDE_I18N`) and rendered by the app script.

---

## 🎨 Customization

- **Colors / spacing / fonts:** edit the CSS variables in `:root` at the top of `<style>`.
- **Add a certification:** add an entry to `CYBERGUIDE_CERTS`.
- **Add a source:** add an item to the matching key in `CYBERGUIDE_SOURCES` (fields: `title`, `publisher`, `cost`, `type`, `lang`, `target`).
- **Change text:** edit the `en` dictionary in `CYBERGUIDE_I18N`.
- If you add a new external domain (fonts, etc.), update the **Content-Security-Policy** meta tag.

---

## 🌐 Browser Support & Accessibility

- Works in current Chrome, Edge, Firefox and Safari (desktop and mobile).
- Skip-to-content link, visible focus rings, semantic landmarks.
- Respects `prefers-reduced-motion`.
- Light color scheme with strong text contrast.

---

## ⚖️ Legal & Ethics

- This is a **reference hub**. Always confirm current pricing and syllabus on each platform's own site before paying.
- **Use everything here only on systems you own or are explicitly authorized to test.** Unauthorized access is illegal.
- Third-party names and trademarks belong to their respective owners; this project is not affiliated with them.

---

<div align="center">

**Pick a phase. Start today.** 🚀
*The roadmap doesn't move — but you can start anywhere on it that matches what you already know.*

</div>
