<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=160&section=header&text=Dachi%20Sulava&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=AI%20Developer%20%7C%20Claude%20Agents%20and%20Voice%20%7C%20IT%20Automation&descSize=16&descAlignY=60"/>
</p>

<p align="center">
  <a href="https://dachisu.github.io/"><img src="https://img.shields.io/badge/Portfolio-1faf6a?style=flat-square&logo=googlechrome&logoColor=white" /></a>
  <a href="https://dachisu.github.io/assets/Dachi_Sulava_Resume.pdf"><img src="https://img.shields.io/badge/Resume%20(PDF)-334155?style=flat-square&logo=readthedocs&logoColor=white" /></a>
  <a href="mailto:dachisulava2@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/New%20York%20City%20area-1a365d?style=flat-square&logo=googlemaps&logoColor=white" />
  <img src="https://img.shields.io/badge/Open%20to%20Work-22c55e?style=flat-square" />
</p>

---

## 👋 About Me

I'm Dachi, an AI developer in the New York City area and co-founder of **Edge Capital Research LLC**. I spent five
years in the U.S. Air Force keeping computers, networks and accounts working for thousands of people. I'm currently
an AI developer and cybersecurity analyst at **Ziva Tech Solutions** on a SkillBridge internship, building AI tools for
the team and its clients, including a cybersecurity posture program. At Edge Capital Research
I built EdGe, a voice-driven AI command center for our trading research.

I build mostly with Claude and Claude Code. I talk to the people who will use a tool first, ship a small version, and
improve it from their feedback. I also run the operations side myself: access control, backups, monitoring, and a
code review before anything ships.

🔭 Currently at Ziva Tech Solutions (SkillBridge internship) · 📍 New York City area · 💼 Open to AI developer, AI enablement and automation roles

---

## 🧾 Receipts

| | |
|---|---|
| **12+** | typed tools my Claude agent uses to query live data, read code, write reports and drive the interface |
| **0.3 s** | voice navigation in EdGe, down from 12-18 s after I traced the delays one by one |
| **18** | verified defects found and fixed by a multi-agent adversarial code review |
| **30 min → 1 min** | a security questionnaire, filled out by an AI tool I built |
| **2,000+** | people who used the automated document redaction tool I built in the Air Force |
| **11,000** | devices scanned by my PowerShell compliance script, clearing 3,700 vulnerabilities |

---

## 🚀 What I'm Building

### 🔹 [EdGe](https://dachisu.github.io/#edge): AI Command Center for Trading Research
A self-hosted, Bloomberg-terminal-style command center with a Claude agent and two-way voice built in. It brings live
futures data, news, an economic calendar, options and correlation views into one screen, and the agent answers
questions, opens any screen and writes reports by text or voice.
- Claude agent with **12+ typed tools** and cached system prompts for speed and cost
- Push-to-talk from any screen; voice navigation answers in about **0.3 s**
- Pulls live trade data from an undocumented, token-authenticated REST API and tracks drawdown against account limits in real time
- Token-gated API, read-only gateway to the trading engine, watchdog, nightly backups and push alerts

![EdGe Command Center: live futures chart and the EdGe AI box](assets/edge-command-center.webp)

`Python` · `FastAPI` · `React` · `Vite` · `Claude API` · `ElevenLabs` · `Tailscale`

[More screens →](https://dachisu.github.io/#edge)

### 🔹 [Prop Trader App](https://dachisu.github.io/#app): Journal, Rule Guardrails & Verified Community (in development)
An app for futures traders who run funded (prop firm) accounts, for web, iPhone and iPad, and Mac and Windows desktop,
which my co-founder and I are building at Edge Capital Research.
- Watches every account against its prop firm's drawdown, daily loss and consistency rules and flags the ones at risk
- Account health score, breach simulator, trade journal and an optional AI coach that shows exactly what data it sends
- Community where posts carry broker-verified trades, so reputation comes from real records
- 84-screen spec and a clickable prototype that passed 4 rounds of scripted QA (39 fixes) in light and dark themes

![The app on iPhone and iPad, demo data](assets/app-ios.webp)

`Product design` · `Prototyping` · `Scripted QA` · `iOS / iPadOS layouts` · `Claude Code`

[More screens →](https://dachisu.github.io/#app)

### 🔹 [AI Tools at Ziva Tech Solutions](https://dachisu.github.io/#ziva) (SkillBridge internship, current)
Tools I build with Claude for Ziva and its clients:
- **AeroShield**, a cybersecurity posture program: continuous compliance against TSA requirements, NIST CSF 2.0, the CISA performance goals and PCI DSS, configuration drift, risk with what-if, AI governance, tabletop exercises, an AI pre-screener and a redaction assistant

![AeroShield 3D airport view at night, layout altered and labels removed, synthetic data](assets/aero-3d.webp)

- **Decision-as-a-Program**: a formal decision schema with a governed AI agent that interviews stakeholders and shows what would flip the decision, ending in a signer-ready package with a hash-chained audit trail

![Decision-as-a-Program trade study screen, fictional data](assets/dap-hud.webp)

- A security questionnaire auto-fill tool that cuts about 30 minutes of work to about 1 minute
- An AI pre-screener and a budget analyzer; I demo the tools to client companies and taught 5 people safe AI-assisted coding

`Claude` · `Claude Code` · `Python` · `AWS` · `Google Workspace`

[More screens →](https://dachisu.github.io/#ziva)

### 🔹 Air Force IT Automation (U.S. Air Force, since 2021)
- A PowerShell compliance script, tested on a 10-computer lab and rolled out with SCCM, that scanned **11,000 devices** and cleared **3,700 vulnerabilities** across several bases
- A two-server Windows imaging system that imaged **506 computers at 5x the speed**, saving about 200 labor hours a year
- An automated document redaction tool used by **2,000+ people** so files could be shared safely with wider audiences
- Designed and taught a technical training program that certified **284 people** across 62 job roles

`PowerShell` · `SCCM` · `Microsoft Intune` · `Active Directory` · `Entra ID` · `Microsoft 365`

---

## 🧩 Side Projects

### 🔹 [FirmDesk](https://dachisu.github.io/#firm): Private AI Assistant for Tax Firms
Drafts client letters in the firm's own voice, explains IRS and state notices and drafts the reply, answers staff
questions from the firm's own procedures, and writes the security plan every tax preparer must keep. It runs on the
firm's own machine, and nothing that identifies a client reaches the AI model.
- A gate swaps names, SSNs, EINs, account numbers and addresses for placeholders before text leaves the machine, then restores them locally
- AI use log with counts only, never content; roles, two-step sign-in, encryption at rest, tamper-evident audit log
- **138** automated tests

![FirmDesk new draft screen with the client-protection panel](assets/firmdesk-draft.webp)

`Python` · `Claude API` · `Pydantic` · `cryptography` · `python-docx`

[More screens →](https://dachisu.github.io/#firm)

### 🔹 [Allocate](https://dachisu.github.io/#alloc): Facilities Budget Optimizer
Takes a budget and the repairs, replacements and compliance items across an organisation's buildings, and returns the
plan that buys the most risk reduction for the money, with a reason next to every line.
- Integer program (SciPy's HiGHS solver) picks which needs to fund and in which year
- Budget sweep and side-by-side scenarios show what extra money buys
- Board report in Word, CSV and Markdown, with the summary written by Claude or by templates; **281** automated tests

![Allocate plan screen: 29 needs funded, 62% risk reduction](assets/allocate-plan.webp)

`Python` · `SciPy (HiGHS)` · `NumPy` · `Claude API` · `python-docx`

[More screens →](https://dachisu.github.io/#alloc)

### 🔹 [Nani Design](https://dachisu.github.io/#nani): 3D Interior Design Studio
A desktop app for designing a room or a whole apartment with scanned 3D models, scanned materials and captured skies,
then walking through it or rendering a photo-real still.
- GPU path-traced Photo mode with an AI denoiser, so a photo takes seconds
- Mood board: drop in pictures of pieces and finishes, Claude tags each one, and the app proposes layouts
- 90 models, 56 materials and 12 skies from free CC0 libraries

![Nani Design: a dark green study rendered at night](assets/nani-study.webp)

`JavaScript` · `three.js` · `WebGPU` · `Electron` · `Claude API`

[More screens →](https://dachisu.github.io/#nani)

> 🔒 Source code for every project here is private (EdGe and the app are company IP; Ziva and Air Force work belongs to
> them). Happy to walk through any of it on a call.

---

## 🛠 Tech Stack

#### AI
<a href="https://www.anthropic.com/claude"><img src="https://img.shields.io/badge/Claude-191919?style=for-the-badge&logo=claude&logoColor=D97757" /></a>
<img src="https://img.shields.io/badge/Claude%20Code-191919?style=for-the-badge&logo=anthropic&logoColor=white" />
<img src="https://img.shields.io/badge/MCP%20Servers-191919?style=for-the-badge&logo=anthropic&logoColor=white" />
<img src="https://img.shields.io/badge/ElevenLabs-191919?style=for-the-badge&logo=elevenlabs&logoColor=white" />
<img src="https://img.shields.io/badge/ChatGPT-191919?style=for-the-badge&logo=openai&logoColor=white" />
<img src="https://img.shields.io/badge/Gemini-191919?style=for-the-badge&logo=googlegemini&logoColor=8E75B2" />

#### Languages
[![](https://skillicons.dev/icons?i=py,powershell,js,html,css)](https://skillicons.dev)

#### Backend & Frontend
[![](https://skillicons.dev/icons?i=fastapi,flask,nodejs,react,vite,electron)](https://skillicons.dev)

#### 3D, Data & Optimization
[![](https://skillicons.dev/icons?i=threejs)](https://skillicons.dev)
<img src="https://img.shields.io/badge/WebGPU-191919?style=for-the-badge&logo=webgpu&logoColor=white" />
<img src="https://img.shields.io/badge/NumPy-191919?style=for-the-badge&logo=numpy&logoColor=4DABCF" />
<img src="https://img.shields.io/badge/SciPy%20(HiGHS)-191919?style=for-the-badge&logo=scipy&logoColor=8CAAE6" />
<img src="https://img.shields.io/badge/Pydantic-191919?style=for-the-badge&logo=pydantic&logoColor=E92063" />

#### Security
<p>
<img src="https://img.shields.io/badge/CompTIA%20Security%2B-191919?style=for-the-badge&logo=comptia&logoColor=C8202F" />
<img src="https://img.shields.io/badge/Tenable%20Nessus-191919?style=for-the-badge&logo=tenable&logoColor=00A6CE" />
<img src="https://img.shields.io/badge/Semgrep-191919?style=for-the-badge&logo=semgrep&logoColor=27E9A5" />
<img src="https://img.shields.io/badge/Bandit-191919?style=for-the-badge&logo=python&logoColor=FFD43B" />
<img src="https://img.shields.io/badge/pip--audit-191919?style=for-the-badge&logo=pypi&logoColor=white" />
</p>

#### Cloud, Systems & Data
[![](https://skillicons.dev/icons?i=aws,azure,docker,linux,ubuntu,windows,sqlite,github,vscode)](https://skillicons.dev)

<p>
<img src="https://img.shields.io/badge/Microsoft%20Intune-191919?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAyNCAyNCc+PHBhdGggZmlsbD0nI0YyNTAyMicgZD0nTTEgMWgxMHYxMEgxeicvPjxwYXRoIGZpbGw9JyM3RkJBMDAnIGQ9J00xMyAxaDEwdjEwSDEzeicvPjxwYXRoIGZpbGw9JyMwMEE0RUYnIGQ9J00xIDEzaDEwdjEwSDF6Jy8+PHBhdGggZmlsbD0nI0ZGQjkwMCcgZD0nTTEzIDEzaDEwdjEwSDEzeicvPjwvc3ZnPg==" />
<img src="https://img.shields.io/badge/Entra%20ID-191919?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAyNCAyNCc+PHBhdGggZmlsbD0nI0YyNTAyMicgZD0nTTEgMWgxMHYxMEgxeicvPjxwYXRoIGZpbGw9JyM3RkJBMDAnIGQ9J00xMyAxaDEwdjEwSDEzeicvPjxwYXRoIGZpbGw9JyMwMEE0RUYnIGQ9J00xIDEzaDEwdjEwSDF6Jy8+PHBhdGggZmlsbD0nI0ZGQjkwMCcgZD0nTTEzIDEzaDEwdjEwSDEzeicvPjwvc3ZnPg==" />
<img src="https://img.shields.io/badge/Microsoft%20365-191919?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAyNCAyNCc+PHBhdGggZmlsbD0nI0YyNTAyMicgZD0nTTEgMWgxMHYxMEgxeicvPjxwYXRoIGZpbGw9JyM3RkJBMDAnIGQ9J00xMyAxaDEwdjEwSDEzeicvPjxwYXRoIGZpbGw9JyMwMEE0RUYnIGQ9J00xIDEzaDEwdjEwSDF6Jy8+PHBhdGggZmlsbD0nI0ZGQjkwMCcgZD0nTTEzIDEzaDEwdjEwSDEzeicvPjwvc3ZnPg==" />
<img src="https://img.shields.io/badge/SCCM-191919?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAyNCAyNCc+PHBhdGggZmlsbD0nI0YyNTAyMicgZD0nTTEgMWgxMHYxMEgxeicvPjxwYXRoIGZpbGw9JyM3RkJBMDAnIGQ9J00xMyAxaDEwdjEwSDEzeicvPjxwYXRoIGZpbGw9JyMwMEE0RUYnIGQ9J00xIDEzaDEwdjEwSDF6Jy8+PHBhdGggZmlsbD0nI0ZGQjkwMCcgZD0nTTEzIDEzaDEwdjEwSDEzeicvPjwvc3ZnPg==" />
<img src="https://img.shields.io/badge/VMware-191919?style=for-the-badge&logo=vmware&logoColor=white" />
<img src="https://img.shields.io/badge/Tailscale-191919?style=for-the-badge&logo=tailscale&logoColor=white" />
</p>

---

## 🎯 Outside of Code

MMA · weightlifting.

---

## 📬 Get in Touch

- 🌐 **Portfolio**: [dachisu.github.io](https://dachisu.github.io/)
- 📄 **Resume**: [PDF](https://dachisu.github.io/assets/Dachi_Sulava_Resume.pdf)
- 📧 **Email**: [dachisulava2@gmail.com](mailto:dachisulava2@gmail.com)

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=80&section=footer"/>
</p>
