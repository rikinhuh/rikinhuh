# Hi, I'm Rikin 👋

**Penetration tester in New Delhi, moving into AI security.** I test production web apps, APIs,
Android apps and cloud setups, and I also build and run production apps, so I know what it
takes to defend the things I attack.

- 🔎 **Penetration Tester at Alfennzo NextGen** (intern Oct 2025, full-time Feb 2026)
- ☁️ Azure · Cloudflare · AWS · Firebase · MongoDB Atlas
- 🤖 Now learning **AI / LLM security**: red-teaming RAG apps, agents and MCP servers
- ✍️ Walkthroughs on [Medium](https://medium.com/@rikinhuh)

---

### 🛡️ Security work

- Found a **critical unauthenticated Firebase Realtime Database exposure** (full read/write),
  helped the developers lock down the rules, then verified the fix.
- Found session-handling and security-header flaws on partner and admin consoles and tracked
  them through to the fix.
- Authorized assessments of production web, API, Android and cloud assets (Cloudflare,
  AWS S3/CloudFront, Firebase rules, DNS, TLS/HSTS), each finding validated and written up
  for developers and leadership.

### 🚀 Things I've built and secured

> The code is in private company repos. Here's what I did on each.

**[SafeQRs](https://safeqrs.com)**: QR safety stickers. A stranger scans one to alert the owner's
family or call the owner over private WebRTC, without ever seeing their number.
Android/iOS app, Node.js API, website and admin.

- **Security:** phone numbers encrypted with AES-256-GCM, tokens stored as HMAC hashes,
  nonce-based CSP, HSTS, CORS allow-list, zod validation, a NoSQL-injection guard and rate
  limits, covered by 300+ automated tests
- **Testing my own stack:** fixed a rate-limit bypass through a spoofed `X-Forwarded-For` and
  a call screen that would load any URL with microphone access; blocked the TURN relay from
  private and cloud-metadata IPs
- **DevOps:** Azure VMs (NSG rules, Caddy auto-TLS, systemd, nightly MongoDB backups,
  one-command setup); website and admin on Cloudflare Workers with security headers and
  GitHub Actions CI

**[Exchangee](https://exchangee.in)**: a swap app for students across India. Android/iOS app,
Node.js API, website and admin.

- **Security:** per-number OTP limits, idle-session expiry, phone numbers masked in chat,
  Sign in with Apple revoked on account deletion, and a self-hosted CLIP model that blocks
  unsafe photos before they go live
- **DevOps:** Azure VM behind Caddy, MongoDB Atlas with a least-privilege user and IP
  allow-list, read-only deploy keys, nightly backups, website and admin auto-deployed to
  Cloudflare Workers

### 🤖 What I'm working on

A 6-month AI security plan, starting **30 Nov 2026**:

1. How LLMs work → building RAG apps, agents and MCP servers
2. Breaking them: **OWASP Top 10 for LLM Apps & Agentic AI**, prompt injection, data leaks
3. Defending them: guardrails, least-privilege tools, a CI gate on attack success rate
4. Proving it: write-ups, CTFs (Gandalf, Crucible, Gray Swan Arena) and an AI red-team cert

### 🧰 Toolbox

- **Offensive:** Burp Suite · Nuclei · Katana · Nmap · Metasploit · OWASP ZAP · Wireshark
- **Cloud & DevOps:** Azure · Cloudflare · AWS · Firebase · MongoDB Atlas · Docker · Caddy · GitHub Actions
- **Code:** Python · JavaScript/TypeScript (Node.js, React Native, Next.js) · Bash

### 📫 Contact

[LinkedIn](https://linkedin.com/in/rikin-rikhi) · [Medium](https://medium.com/@rikinhuh)
