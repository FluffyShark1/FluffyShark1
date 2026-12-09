<h1 align="center">Hey, I'm Landon 👋</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=900&color=7DC4AF&center=true&vCenter=true&width=600&lines=Future+cybersecurity+professional+%F0%9F%9B%A1%EF%B8%8F;Currently+building+Jotsort;Built+a+224-challenge+CTF+platform;Honeypots+%2B+honeytokens+in+production;Breaking+things+to+learn+how+to+defend+them" alt="Future cybersecurity professional. Currently building Jotsort. Built a 224-challenge CTF platform. Honeypots and honeytokens in production." />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-Cybersecurity-7DC4AF?style=for-the-badge&labelColor=0d1117" alt="Focus: Cybersecurity" />
  <a href="https://jotsort.pages.dev"><img src="https://img.shields.io/badge/Now%20building-Jotsort-58a6ff?style=for-the-badge&labelColor=0d1117" alt="Now building: Jotsort" /></a>
  <img src="https://img.shields.io/badge/CTF-Creator-e34c26?style=for-the-badge&labelColor=0d1117" alt="CTF creator" />
</p>

### 🛡️ About Me
- 🎯 Student working toward a career in **cybersecurity**
- 🚀 Right now I'm focused on **[Jotsort](https://jotsort.pages.dev)**, an AI organizer for students that I'm building with security at its core
- 🚩 I **build capture-the-flag competitions**: challenges, scoring, and the platform they run on
- 🔐 I design apps **security-first**: verified sign-in, hashed sessions, strict browser policies, rate limits, and live attack detection
- 🍯 My production app runs **honeypots and honeytokens** that alert my phone the moment someone probes it
- 🌱 Always learning something new

### 🔍 Security areas I build challenges and lessons for
<p>
<img src="https://img.shields.io/badge/Cryptography-161b22?style=for-the-badge&logoColor=7DC4AF&labelColor=161b22&color=161b22" alt="Cryptography" /> <img src="https://img.shields.io/badge/Digital%20Forensics-161b22?style=for-the-badge&logoColor=7DC4AF&labelColor=161b22&color=161b22" alt="Digital Forensics" /> <img src="https://img.shields.io/badge/Network%20Analysis-161b22?style=for-the-badge&logoColor=7DC4AF&labelColor=161b22&color=161b22" alt="Network Analysis" /> <img src="https://img.shields.io/badge/Web%20Security-161b22?style=for-the-badge&logoColor=7DC4AF&labelColor=161b22&color=161b22" alt="Web Security" /> <img src="https://img.shields.io/badge/Reverse%20Engineering-161b22?style=for-the-badge&logoColor=7DC4AF&labelColor=161b22&color=161b22" alt="Reverse Engineering" /> <img src="https://img.shields.io/badge/Incident%20Response-161b22?style=for-the-badge&logoColor=7DC4AF&labelColor=161b22&color=161b22" alt="Incident Response" /> <img src="https://img.shields.io/badge/Encoding-161b22?style=for-the-badge&logoColor=7DC4AF&labelColor=161b22&color=161b22" alt="Encoding" />
</p>

---

## 🚀 Current Focus: Jotsort
> **[jotsort.pages.dev](https://jotsort.pages.dev)** · *private beta with invited testers*

An AI organizer for students: type or say anything, and it files it into your calendar, tasks, notes, classes, shifts, money, and workouts. Syncs across devices, works offline, and sends reminders as phone notifications.

**🛡️ Built with defense in depth**
- **Authentication:** Google sign-in with full token signature checks, invite-only accounts, and guessing limits
- **Sessions:** random 256-bit tokens in locked-down cookies, stored only as SHA-256 hashes, plus step-up sign-in for admin tools
- **Encryption:** every note sealed with AES-256-GCM using a separate key per account
- **Request protection:** CSRF and origin checks, a strict Content Security Policy, and clickjacking protection
- **Abuse limits:** per-user AI limits, a hard spending cap, a storage cap, and feedback throttling
- **Deception:** honeypots and decoy data that waste attackers' time, and **honeytokens** that identify where a stolen fake key came from
- **Auto-defense:** attackers are blocked at the edge and checked against AbuseIPDB and GreyNoise threat intelligence, and confirmed attacks are **reported to AbuseIPDB** (20+ so far)
- **Detection:** real-time attack alerts to my phone, a 30-day security event log, and a tamper-evident audit log

📄 **[Read the security write-up and the 19-layer walkthrough deck →](https://github.com/FluffyShark1/jotsort-security)**

`Cloudflare Workers` `D1` `Claude API` `Web Push` `JavaScript`

---

## 🚩 Featured Security Project: CTF Platform
> 🔒 *Private repo: it contains the competition's answer flags*

An educational capture-the-flag competition I built from scratch and run on Cloudflare's edge.
- **224 competition challenges** across encoding, cryptography, digital forensics, network analysis, web security, reverse engineering, and incident response
- **24 practice puzzles** and **30 guided lessons** with objectives, methods, worked examples, and knowledge checks
- Real evidence to investigate: **160 inline** and **64 downloadable** artifacts, with no live vulnerable targets needed
- Event controls (closed by default), per-challenge timing, exact flag validation, points, live standings, and printable certificates
- Organizer tools: answer sheets, review actions, player management, login-key resets, and CSV export
- **Security design:** flags stay server-side and are stripped from player responses, the organizer answer endpoint is separately authorized, and the event gate keeps practice and competition apart

`Cloudflare Workers` `D1` `JavaScript` `HTML/CSS`

## 🗂️ Other projects

**TalentIQ** · Career-fair recruiting prototype · 🔒 *private*
> QR check-in, resume intake, recruiter notes, and an AI assistant that runs entirely in the browser. **Audit trail** for workflow changes, **version checks** that prevent silent overwrites, **human approval gates** before anything advances, and synthetic candidate data so no real person's information is used.
>
> `React` `TypeScript` `WebLLM` `Cloudflare D1 + R2`

**Daybook** · AI daily notebook · 🔒 *private*
> A rich-text journal that pulls tasks, events, and reminders out of what you write and links each one back to its source. Account-scoped records, autosave, and recovery.
>
> `React` `TypeScript` `Tiptap` `Cloudflare Workers AI`

---

### 🧰 Things I code with
**Languages**<br/>
<img src="https://skillicons.dev/icons?i=html,css,js,ts,python,java,r,bash" alt="HTML, CSS, JavaScript, TypeScript, Python, Java, R, Bash" />

**Frameworks & tools**<br/>
<img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,vite,nodejs,cloudflare,sqlite,github" alt="React, Next.js, Tailwind CSS, Vite, Node.js, Cloudflare, SQLite, GitHub" />

Also: Drizzle ORM · Zod · shadcn/ui and Radix · WebLLM (AI that runs in the browser) · Claude API

## 📊 My GitHub Stats
<a href="https://github.com/FluffyShark1">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=FluffyShark1&theme=github_dark" alt="GitHub profile details" />
</a>
<a href="https://github.com/FluffyShark1">
  <img src="./languages.svg" height="220" alt="Top languages across 7 projects: HTML 39.5%, JavaScript 30.6%, TypeScript 27.2%, Shell 1.7%, CSS 0.9%, Python under 0.1%. Also Java and R." />
</a>

---

<p align="center"><sub>Most of my repos are private because they hold competition answers or personal data. Happy to walk through any of them.</sub></p>
