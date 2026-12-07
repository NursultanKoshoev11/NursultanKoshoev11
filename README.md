<h1 align="center">👋 Hi, I'm Nursultan Koshoev</h1>

<p align="center">
  <strong>Security &amp; Compliance Engineer</strong> — SOC 2 · HIPAA · Cloud &amp; CI/CD Security<br/>
  I own the SOC 2 Type I and HIPAA readiness program of a healthcare product:<br/>
  25 security policies, 130+ controls in Drata, and the infrastructure underneath them.
</p>

<p align="center">
  🔭 Currently <strong>Security Officer &amp; DevSecOps Engineer at AidXR</strong> — clinician-supervised VR therapy, PHI in scope<br/>
  🧰 Day to day: <strong>Drata, Google Cloud, Linux, Docker, GitHub Actions, Trivy, Prometheus/Grafana</strong><br/>
  💬 Ask me about <strong>SOC 2 and HIPAA readiness, evidence automation, access control, CI/CD security</strong><br/>
  ⚡ I came into security from engineering — 4 years of C++ before this, which is why I fix the
  infrastructure instead of filing a finding against it
</p>

<p align="center">
  <a href="https://t.me/koshoevv"><img src="https://img.shields.io/badge/Telegram-@koshoevv-26A5E4?logo=telegram&style=flat" /></a>
  <a href="https://www.linkedin.com/in/nursultankoshoev"><img src="https://img.shields.io/badge/LinkedIn-nursultankoshoev-0A66C2?logo=linkedin&style=flat" /></a>
  <a href="mailto:nursultankosoev2@gmail.com"><img src="https://img.shields.io/badge/Email-nursultankosoev2@gmail.com-EA4335?logo=gmail&style=flat" /></a>
</p>

---

<h2>🔐 What I actually run</h2>

<ul>
  <li><strong>Compliance program</strong> — SOC 2 Type I and HIPAA readiness in Drata: 25 policies approved by the CEO, evidence base for 130+ controls, vendor risk (reviewing providers' SOC 2 reports), security awareness training.</li>
  <li><strong>Access control</strong> — least privilege with an access register and a documented approval workflow, MFA everywhere, administrative access over VPN only.</li>
  <li><strong>Evidence from systems, not screenshots</strong> — centralised tamper-resistant log retention in Google Cloud with keyless access through workload identity federation, file integrity monitoring with alerting.</li>
  <li><strong>Backups that are actually tested</strong> — encrypted off-site backups with automated restore verification every 6 hours, plus disaster recovery and incident response exercises.</li>
  <li><strong>CI/CD security</strong> — Trivy, govulncheck and Dependabot as pipeline gates, monthly infrastructure scanning, remediation SLAs, and a release gate requiring second-person approval.</li>
</ul>

<h2>🛠 Tech Stack &amp; Tools</h2>
<p>
  <img src="https://img.shields.io/badge/SOC%202-Type%20I%20readiness-1f4e79?style=flat" />
  <img src="https://img.shields.io/badge/HIPAA-readiness-1f4e79?style=flat" />
  <img src="https://img.shields.io/badge/Drata-Compliance%20Automation-6246ea?style=flat" />
  <img src="https://img.shields.io/badge/Google%20Cloud-Workload%20Identity-4285F4?logo=googlecloud&logoColor=white&style=flat" />
  <img src="https://img.shields.io/badge/Linux-System%20Hardening-FCC624?logo=linux&logoColor=black&style=flat" />
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=flat" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-CI%2FCD%20Security-2088FF?logo=githubactions&logoColor=white&style=flat" />
  <img src="https://img.shields.io/badge/Trivy-Container%20Scanning-1904DA?style=flat" />
  <img src="https://img.shields.io/badge/govulncheck-Go%20Vulnerabilities-00ADD8?logo=go&logoColor=white&style=flat" />
  <img src="https://img.shields.io/badge/Prometheus%20%7C%20Grafana-Monitoring-E6522C?logo=prometheus&logoColor=white&style=flat" />
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=flat" />
  <img src="https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white&style=flat" />
  <img src="https://img.shields.io/badge/C++-11/14/17/20-blue?logo=c%2B%2B&style=flat" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white&style=flat" />
</p>

<h2>📦 Security Projects</h2>

<table width="100%">
  <thead>
    <tr>
      <th>Project</th>
      <th>What it does</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong><a href="https://github.com/NursultanKoshoev11/apify-website-security-posture">Website Security &amp; Compliance Posture Checker</a></strong><br/><sub>Python · Apify Actor</sub></td>
      <td>Give it a list of domains, get back TLS and certificate state, HTTPS enforcement, security headers, cookie flags and SPF/DMARC/CAA records — every finding mapped to the control it fails, with the remediation text, so the output goes straight into a vendor security questionnaire or a SOC 2 remediation plan. Deliberately passive: no scanning, no payloads, no probing.</td>
      <td>Working</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/NursultanKoshoev11/CyberControlKG">Cyber Control KG</a></strong></td>
      <td>On-premise-first platform for IT asset inventory, vulnerability management, remediation tracking, cyber-risk prioritisation and compliance evidence. Orchestrates approved scanners and turns their output into accountable remediation work: <code>Asset → Finding → Risk → Remediation task → Verification → Report</code>.</td>
      <td>In progress</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/NursultanKoshoev11/CVESearch">CVE Atlas</a></strong><br/><sub>Go</sub></td>
      <td>External attack surface management and vulnerability intelligence — identifying publicly observable risk without publishing an open catalogue of vulnerable assets.</td>
      <td>Early (foundation milestone)</td>
    </tr>
  </tbody>
</table>

<h2>🎓 Education</h2>
<p>
  <strong>BSc, Information Security</strong> — Kyrgyz State Technical University named after I. Razzakov, 2020–2024
</p>

<h2>🎮 Before security: 4 years of C++ and game development</h2>

<p>
  Unreal Engine developer at <strong>4tale Production</strong> (2022–2025) and <strong>Midnight.Works</strong> (2025–2026):
  gameplay systems, multiplayer logic and high-performance simulations for PC, consoles and VR.
  Nine shipped titles. That background is the reason I read code and infrastructure rather than only policy.
</p>

<details>
<summary><strong>Shipped titles</strong></summary>

<br/>

<table width="100%">
  <thead>
    <tr>
      <th>Project</th>
      <th>Platform</th>
      <th>Links</th>
      <th>My Role</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Train VR</strong></td>
      <td>VR (Oculus, Vive, Quest)</td>
      <td><a href="https://vkplay.ru/play/game/imperatorskij-poezd-41136/">VK Play</a></td>
      <td>+20% FPS optimization, environment interaction, spatial audio</td>
    </tr>
    <tr>
      <td><strong>Dissonators – FPS</strong></td>
      <td>PC (Steam)</td>
      <td><a href="https://store.steampowered.com/app/2498610/Dissonators/">Steam</a></td>
      <td>Weapon systems, custom movement, character abilities</td>
    </tr>
    <tr>
      <td><strong>Action RPG – NNNA</strong></td>
      <td>PC</td>
      <td><a href="https://www.youtube.com/watch?v=g4IupkEna8g&ab_channel=ForVideo">YouTube Demo</a></td>
      <td>Melee/ranged combat, inventory &amp; crafting, AI, progression</td>
    </tr>
    <tr>
      <td><strong>Robot War</strong></td>
      <td>PlayStation</td>
      <td><a href="https://store.playstation.com/en-us/product/UB1015-CUSA52699_00-0485269059571399">PS Store</a></td>
      <td>Ballistics optimization, ability system, survival mechanics</td>
    </tr>
    <tr>
      <td><strong>Drift Car</strong></td>
      <td>PlayStation</td>
      <td><a href="https://store.playstation.com/en-us/product/UB1028-CUSA51311_00-0852894270056824">PS Store</a></td>
      <td>Drift physics, responsive controls, real-time scoring</td>
    </tr>
    <tr>
      <td><strong>Car Dealer Garage Simulator 2025</strong></td>
      <td>PlayStation</td>
      <td><a href="https://store.playstation.com/en-us/concept/10016647">PS Store</a></td>
      <td>Car interaction (wash/repair/paint), upgrades, sales flow, economy</td>
    </tr>
    <tr>
      <td><strong>Wash Business Simulator</strong></td>
      <td>PlayStation</td>
      <td><a href="https://store.playstation.com/en-us/concept/10014927">PS Store</a></td>
      <td>Pressure-washing mechanics, business customization, dynamic dirt</td>
    </tr>
    <tr>
      <td><strong>AMBULANCE 911 SIMULATOR</strong></td>
      <td>PlayStation</td>
      <td><a href="https://store.playstation.com/en-us/concept/10011635">PS Store</a></td>
      <td>Life-saving mechanics, triage system, emergency vehicle handling</td>
    </tr>
    <tr>
      <td><strong>MX Dirt Bike</strong></td>
      <td>PlayStation</td>
      <td><a href="https://store.playstation.com/en-us/product/UB0714-CUSA49557_00-0564484695029743">PS Store</a></td>
      <td>Motocross physics, competitive AI, bike customization, career mode</td>
    </tr>
  </tbody>
</table>

</details>

<h2>📫 Let's Connect</h2>
<p>
  <strong>Location:</strong> Bishkek, Kyrgyzstan (UTC+6) — remote-first, overlap with EU and US East hours<br/>
  <strong>Telegram:</strong> <a href="https://t.me/koshoevv">@koshoevv</a><br/>
  <strong>LinkedIn:</strong> <a href="https://www.linkedin.com/in/nursultankoshoev">nursultankoshoev</a><br/>
  <strong>Email:</strong> <a href="mailto:nursultankosoev2@gmail.com">nursultankosoev2@gmail.com</a><br/>
  <strong>Portfolio:</strong> <a href="https://nursultankoshoev11.github.io/portfolio/" target="_blank" rel="noopener">nursultankoshoev11.github.io/portfolio</a>
</p>
