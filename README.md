<h1 align="center">Hi, I'm Rikin 👋</h1>

<p align="center">
  <b>Penetration Tester · Web, API, Cloud &amp; AI Security · New Delhi</b><br>
  I break production apps for a living, and I build and run them too, so I know what it takes to defend them.
</p>

<p align="center">
  <a href="https://linkedin.com/in/rikin-rikhi"><img src="https://img.shields.io/badge/LinkedIn-rikin--rikhi-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://medium.com/@rikinhuh"><img src="https://img.shields.io/badge/Medium-@rikinhuh-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"></a>
  <a href="https://safeqrs.com"><img src="https://img.shields.io/badge/Live-safeqrs.com-1f8a70?style=for-the-badge" alt="safeqrs.com"></a>
  <a href="https://exchangee.in"><img src="https://img.shields.io/badge/Live-exchangee.in-c6f432?style=for-the-badge&labelColor=333333" alt="exchangee.in"></a>
</p>

---

### 👨‍💻 About me

- 🔎 **Penetration Tester at Alfennzo NextGen**: intern Oct 2025, full-time Feb 2026 (promoted in four months)
- 🛡️ I test production **web apps, APIs, Android apps and cloud setups**
- 🚀 I build, secure and deploy **[SafeQRs](https://safeqrs.com)** and **[Exchangee](https://exchangee.in)** on Azure + Cloudflare
- 🤖 Now learning **AI / LLM security**: red-teaming RAG apps, agents and MCP servers
- ✍️ CTF walkthroughs on **[Medium](https://medium.com/@rikinhuh)** ([index](https://github.com/rikinhuh/ctf-writeups))

### 🛡️ Security work

- Found a **critical unauthenticated Firebase Realtime Database exposure** (full read/write),
  helped the developers lock down the rules, then verified the fix.
- Found session-handling and security-header flaws on partner and admin consoles and tracked
  them through to the fix.
- Authorized assessments of production web, API, Android and cloud assets (Cloudflare,
  AWS S3/CloudFront, Firebase rules, DNS, TLS/HSTS), each finding validated and written up
  for developers and leadership.

### 🚀 Things I've built and secured

> The code is in private company repos. Each has a public **case study**: architecture, security design, what I found and fixed, and DevOps.

#### 📍 [SafeQRs](https://safeqrs.com): QR safety stickers · [case study →](https://github.com/rikinhuh/safeqrs-case-study)

A stranger scans the sticker to alert the owner's family or call the owner over private WebRTC,
without ever seeing their number. Android/iOS app, Node.js API, website and admin.

- **Security:** phone numbers encrypted with AES-256-GCM, tokens stored as HMAC hashes,
  nonce-based CSP, HSTS, CORS allow-list, zod validation, a NoSQL-injection guard and rate
  limits, covered by 300+ automated tests
- **Testing my own stack:** fixed a rate-limit bypass through a spoofed `X-Forwarded-For` and
  a call screen that would load any URL with microphone access; blocked the TURN relay from
  private and cloud-metadata IPs
- **DevOps:** Azure VMs (NSG rules, Caddy auto-TLS, systemd, nightly MongoDB backups,
  one-command setup); website and admin on Cloudflare Workers with security headers and
  GitHub Actions CI

#### 🔁 [Exchangee](https://exchangee.in): a swap app for students across India · [case study →](https://github.com/rikinhuh/exchangee-case-study)

Android/iOS app, Node.js API, website and admin.

- **Security:** per-number OTP limits, idle-session expiry, phone numbers masked in chat,
  Sign in with Apple revoked on account deletion, and a self-hosted CLIP model that blocks
  unsafe photos before they go live
- **DevOps:** Azure VM behind Caddy, MongoDB Atlas with a least-privilege user and IP
  allow-list, read-only deploy keys, nightly backups, website and admin auto-deployed to
  Cloudflare Workers

### 🤖 What I'm working on

A 6-month AI security plan, starting **30 Nov 2026**. I'm doing it in public in [**ai-security-journey**](https://github.com/rikinhuh/ai-security-journey):

| Month | Focus |
|---|---|
| 1–2 | How LLMs work → build RAG apps, agents and MCP servers |
| 3–4 | Break them: **OWASP Top 10 for LLM Apps & Agentic AI**, prompt injection, data leaks |
| 5 | Defend them: guardrails, least-privilege tools, a CI gate on attack success rate |
| 6 | Prove it: write-ups, CTFs (Gandalf, Crucible, Gray Swan Arena), an AI red-team cert |

### 🧰 Toolbox

**Offensive security**

<p>
  <img src="https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white" alt="Burp Suite">
  <img src="https://img.shields.io/badge/Nuclei-4B5563?style=flat-square" alt="Nuclei">
  <img src="https://img.shields.io/badge/Nmap-4682B4?style=flat-square" alt="Nmap">
  <img src="https://img.shields.io/badge/Metasploit-2596CD?style=flat-square&logo=metasploit&logoColor=white" alt="Metasploit">
  <img src="https://img.shields.io/badge/OWASP_ZAP-000000?style=flat-square&logo=owasp&logoColor=white" alt="OWASP ZAP">
  <img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white" alt="Wireshark">
  <img src="https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white" alt="Kali Linux">
</p>

**Cloud, DevOps & code**

<p>
  <img src="https://skillicons.dev/icons?i=azure,cloudflare,workers,aws,firebase,mongodb,docker,githubactions,linux" alt="Azure, Cloudflare, Workers, AWS, Firebase, MongoDB, Docker, GitHub Actions, Linux">
  <br>
  <img src="https://skillicons.dev/icons?i=py,nodejs,ts,react,nextjs,bash" alt="Python, Node.js, TypeScript, React Native, Next.js, Bash">
</p>
