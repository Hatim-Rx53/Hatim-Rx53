<div align="center">

<img src="assets/cyber-header.svg" alt="Hatim Rampurawala - Cybersecurity &amp; Frontend Engineering" width="100%" />

[![Portfolio](https://img.shields.io/badge/Portfolio-hatimxrampurawala.qzz.io-E53935?style=for-the-badge&logo=vercel&logoColor=white&labelColor=050505)](https://hatimxrampurawala.qzz.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-18181b?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=050505)](https://www.linkedin.com/in/hatim-rampurawala-641353327/)
[![Email](https://img.shields.io/badge/Email-Contact-18181b?style=for-the-badge&logo=gmail&logoColor=E53935&labelColor=050505)](mailto:hatimrampurawala9@outlook.com)

</div>

---

### Interactive Terminal Hub

<details open>
<summary><code>~/hatim/whoami</code> — Identity &amp; Focus</summary>

```yaml
handle: Hatim-Rx53
role: Frontend Engineer & Creative Technologist
focus:
  - Useful software development & interactive web architecture
  - Offensive/defensive cybersecurity & cryptographic tooling
portfolio: https://hatimxrampurawala.qzz.io
```

</details>

<details>
<summary><code>~/hatim/projects --preview</code> — Flagship Builds</summary>

| Project | Architecture &amp; Highlights | Live Deployment |
| :--- | :--- | :--- |
| **Portfolio v2** | Next.js App Router, AMOLED design system, custom typography &amp; motion | [hatimxrampurawala.qzz.io](https://hatimxrampurawala.qzz.io) |
| **StreamIt** | Low-latency media streaming interface with modular player &amp; responsive UI | [Live Preview](https://hatimxrampurawala.qzz.io) |

</details>

<details>
<summary><code>~/hatim/capabilities --matrix</code> — Stack &amp; Tooling</summary>

| Domain | Stack |
| :--- | :--- |
| **Frontend** | TypeScript, React, Next.js, Tailwind CSS, SVG/CSS Motion |
| **Backend &amp; Systems** | Node.js, Python, REST/WebSockets, Linux |
| **Security** | Packet Analysis, Applied Cryptography, Web AppSec |

</details>

<details>
<summary><code>~/hatim/credentials --verify</code> — Experience &amp; Education</summary>

- **Goldman Sachs** — Software Engineering Virtual Experience &amp; Technical Credential
- **IIT Bombay** — Academic &amp; Technical Engineering Credential

</details>

---

### Cryptographic CTF Challenge

<details>
<summary><code>~/security/decrypt-packet</code> — Intercepted Payload (Click to Inspect)</summary>

```text
Source: 192.168.1.53 -> Dest: 10.0.0.1 | Proto: RAW-XOR
Payload (hex):
6d 67 6a 6c 50 43 4a 5f 42 46 74 59 53 1e 18 74
1b 53 19 69 74 5d 4e 59 42 4d 42 4e 4f 56 0b 57
0b 4e 46 4a 42 47 11 0b 17 52 44 5e 6b 4f 44 46
4a 42 45 05 48 44 46 15
```

<details>
<summary>Clue 1 — Encoding</summary>
Not everything in raw text is plain text; look for standard 8-bit hex bytes.
</details>

<details>
<summary>Clue 2 — Key</summary>
Single-byte XOR key = standard port for HTTPS minus 400.
</details>

<details>
<summary>Spoiler — Decoded Flag &amp; One-Line Verifier</summary>

```text
FLAG{hatim_rx53_0x2B_verified} | email: <you@domain.com>
```

```bash
python -c "h='6d676a6c50434a5f42467459531e18741b531969745d4e59424d424e4f560b570b4e464a4247110b1752445e6b4f44464a42450548444615';print(''.join(chr(int(h[i:i+2],16)^0x2B) for i in range(0,len(h),2)))"
```

</details>

</details>

---

### Live Telemetry

<div align="center">

<!-- After first Actions run, replace src with: https://raw.githubusercontent.com/Hatim-Rx53/Hatim-Rx53/output/github-contribution-grid-snake-dark.svg -->
<img src="assets/snake-placeholder.svg" alt="AMOLED Contribution Snake" width="100%" />

<br/><br/>

<img src="https://github-readme-stats.vercel.app/api?username=Hatim-Rx53&show_icons=true&bg_color=050505&border_color=27272a&title_color=E53935&icon_color=E53935&text_color=a1a1aa&hide_border=false" alt="Hatim-Rx53 GitHub Stats" height="165" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Hatim-Rx53&layout=compact&bg_color=050505&border_color=27272a&title_color=E53935&text_color=a1a1aa&hide_border=false" alt="Hatim-Rx53 Top Languages" height="165" />

</div>
