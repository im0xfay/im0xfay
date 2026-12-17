<!--
  im0xfay — profile README
  theme: "Muzan" — near-black + purple (#0a0007 · #2b0a3e · #6A0572 · #C084FC · #B48EAD · #A855F7)
  Every animated element is a third-party SVG renderer referenced as an image:
    capsule-render      gradient header/footer waves + dividers
    readme-typing-svg   handle + rotating taglines
    shields.io          badges
    github-readme-stats stats / streak / top languages
  Nothing here is a GitHub feature; it is markdown <img> pointing at renderers.
-->

<div align="center">

<a href="https://github.com/im0xfay">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a0007,50:6A0572,100:2b0a3e&height=170&width=1200&section=header&text=0xfay&fontSize=46&fontColor=C084FC&fontAlignY=36&desc=Offensive%20Security%20Researcher%20%C2%B7%20CVE%20Research%20%C2%B7%20Exploit%20Development&descAlignY=62&descSize=17" alt="0xfay"/>
</a>

[![handle](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=800&size=52&duration=2600&pause=2400&color=C084FC&center=true&vCenter=true&width=900&height=86&lines=0xfay)](https://github.com/im0xfay)

[![roles](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=2600&pause=1100&color=B48EAD&center=true&vCenter=true&width=920&height=44&lines=CVE%20Research%20%2F%2F%20Exploit%20Development;Root%20cause%20first%2C%20then%20the%20tool;Lab-verified%20or%20it%20does%20not%20ship;The%20bug%20is%20the%20source%2C%20not%20the%20banner;A%20negative%20result%20is%20still%20a%20result)](https://github.com/im0xfay)

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0a0007,50:6A0572,100:0a0007&height=3&width=1000"/>

[![Region](https://img.shields.io/badge/Region-Tokyo%20%C2%B7%20JP-6A0572?style=flat-square&labelColor=0a0007)](https://github.com/im0xfay)
[![Focus](https://img.shields.io/badge/Focus-CVE%20Research-2b0a3e?style=flat-square&labelColor=0a0007)](https://github.com/im0xfay)
[![Mode](https://img.shields.io/badge/Mode-Lab-verified%20or%20it%20does%20not%20ship-2b0a3e?style=flat-square&labelColor=0a0007)](https://github.com/im0xfay)
[![Repos](https://img.shields.io/badge/Repos-26%20public-0a0007?style=flat-square&labelColor=0a0007)](https://github.com/im0xfay?tab=repositories)

`find the root cause · prove it in the lab · report the negative`

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0a0007,50:6A0572,100:0a0007&height=3&width=1000"/>

</div>

---

## `// SIGNAL`

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=im0xfay&show_icons=true&hide_rank=false&count_private=true&include_all_commits=true&bg_color=0a0007&title_color=C084FC&text_color=B48EAD&icon_color=A855F7&border_color=6A0572" alt="stats"/>
<img height="165" src="https://github-readme-streak-stats.herokuapp.com/?user=im0xfay&background=0a0007&border=6A0572&stroke=6A0572&ring=A855F7&fire=C084FC&currStreakLabel=C084FC&sideLabels=B48EAD&dates=8B8B8B&currStreakNum=C084FC&sideNums=C084FC" alt="streak"/>

<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs?username=im0xfay&layout=compact&langs_count=8&hide=html,css&bg_color=0a0007&title_color=C084FC&text_color=B48EAD&icon_color=A855F7&border_color=6A0572" alt="languages"/>

</div>

---

## `// ABOUT`

Offensive security researcher working on **web application exploitation**, **CVE research**, and
**exploit development**. I take a CVE from advisory to a working, reproducible tool: source and
root-cause analysis, sink-coverage audit, faithful lab reconstruction, hostile-condition hardening,
then an operator-grade PoC.

I work against real deployments as well as labs — which is why the tools report **honest status**
instead of wishful `VULN` lines. A signature match is a lead; only observed, repeatable impact is a
finding. When the honest answer is *"this cannot be exploited"*, that is what ships.

- **Focus** — CMS and web-app exploitation (WordPress, Joomla, custom), unauth RCE chains,
  file-upload / auth-bypass / path-traversal classes
- **Method** — root cause → sink coverage → lab → hostile variants → verified PoC
- **Principle** — no false positives; every claim backed by observed evidence

---

## `// METHOD`

```
  Intel         Root Cause        Lab             Exploit          Productionize
  ─────    →    ──────────   →    ──────     →    ─────────   →    ─────────────
  KEV/EPSS      semgrep,           multi-          chain            menu tool,
  + advisory    manual trace,      variant,        candidates,      fallback layering,
  + competitor  sink-coverage      dirty by        lab-raced,       crash-safe mass,
  gap analysis  audit (all sinks)  default         verified         honest status tags
```

Every published tool is **menu-driven**, **starts with no arguments**, **auto-discovers endpoints
(never hardcoded lab paths)**, **self-attacked before release**, and reaches a controlled outcome
rather than merely triggering a bug.

**Verdict ladder** — a vulnerable version alone is never `VULN`; that line needs a real response.

```
SKIP → CLEAN → INFO → UNKNOWN → VULN → PWN
                                   ▲      ▲
                        observable ┘      └ controlled outcome (id / shell / file-write / root)
```

---

## `// ARSENAL`

<div align="center">

<img src="https://skillicons.dev/icons?i=python,php,bash,go,js,mysql,docker,linux,git,redis,nginx&theme=dark" alt="stack"/>

<br/>

[![Burp Suite](https://img.shields.io/badge/Burp%20Suite-web-6A0572?style=flat-square&labelColor=0a0007)](https://github.com/im0xfay)[![Semgrep](https://img.shields.io/badge/Semgrep-audit-2b0a3e?style=flat-square&labelColor=0a0007)](https://github.com/im0xfay)[![sqlmap](https://img.shields.io/badge/sqlmap-injection-2b0a3e?style=flat-square&labelColor=0a0007)](https://github.com/im0xfay)[![nuclei](https://img.shields.io/badge/nuclei-scan-2b0a3e?style=flat-square&labelColor=0a0007)](https://github.com/im0xfay)[![Ghidra](https://img.shields.io/badge/Ghidra-RE-2b0a3e?style=flat-square&labelColor=0a0007)](https://github.com/im0xfay)[![FOFA](https://img.shields.io/badge/FOFA-recon-6A0572?style=flat-square&labelColor=0a0007)](https://github.com/im0xfay)[![Shodan](https://img.shields.io/badge/Shodan-recon-6A0572?style=flat-square&labelColor=0a0007)](https://github.com/im0xfay)[![Docker](https://img.shields.io/badge/Docker-lab-2b0a3e?style=flat-square&labelColor=0a0007)](https://github.com/im0xfay)

</div>

---

## `// INVENTORY` — 26 public repositories

<details open>
<summary><b>lab-verified research, tooling and honest negatives</b></summary>

<br/>

| Repository | Focus | Stack |
|---|:--|:--|
| [`CVE-2026-142142`](https://github.com/im0xfay/CVE-2026-142142) | Fabrik <=5.5 unauth placeholder code injection -> RCE. PoC (menu-first), lab recipe, full sin… | `Python` |
| [`CVE-2026-120523`](https://github.com/im0xfay/CVE-2026-120523) | UserPro <=5.1.17 unauth privilege escalation to administrator via form_role (PoC, lab recipe,… | `Python` |
| [`CVE-2026-83529-FEU`](https://github.com/im0xfay/CVE-2026-83529-FEU) | Front End Users <=3.2.35 unauth WP account takeover / admin creation PoC | `PHP` |
| [`CVE-2026-144346`](https://github.com/im0xfay/CVE-2026-144346) | JetAppointment <= 2.5.3 - unauthenticated PHP Object Injection via meta field in appointment… | `PHP` |
| [`0xfay-lab-verified`](https://github.com/im0xfay/0xfay-lab-verified) | lab-verified CVE PoC audit — 32 verified, evidence-backed, no false claims | `Python` |
| [`CVE-2026-126542`](https://github.com/im0xfay/CVE-2026-126542) | WWBN AVideo LoginWordPress unauthenticated account takeover — PoC, lab, root cause analysis | `Python` |
| [`CVE-2026-136988`](https://github.com/im0xfay/CVE-2026-136988) | Extra Product Options & Add-Ons for WooCommerce <= 7.6.2 — unauthenticated arbitrary file upl… | `Python` |
| [`CVE-2026-124997`](https://github.com/im0xfay/CVE-2026-124997) | WP Remote Users Sync <=2.3.0 unauthenticated privilege escalation → account takeover. PoC, la… | `Python` |
| [`CVE-2026-18322`](https://github.com/im0xfay/CVE-2026-18322) | Smart Popup by Supsystic <=1.12.0: unauth nonce leak -> admin privesc -> RCE. PoC + lab notes… | `PHP` |
| [`CVE-2026-7275`](https://github.com/im0xfay/CVE-2026-7275) | (MSA-26-0006 / MDL-88423) — Moodle repository_googledocs path traversal to RCE: operator PoC,… | `Python` |
| [`CVE-2026-PHP-SESSION-CHAIN`](https://github.com/im0xfay/CVE-2026-PHP-SESSION-CHAIN) | + CVE-2026-126714 (phpAfterShell) — analysis, lab reproduction with a real Guzzle gadget chai… | `Python` |
| [`CVE-2026-123007`](https://github.com/im0xfay/CVE-2026-123007) | nginx2shell (CVE-2026-123007 / CVE-2026-123633) — analisa root cause + kenapa ini TIDAK layak… | `Python` |
| [`CVE-2026-124990`](https://github.com/im0xfay/CVE-2026-124990) | Masteriyo LMS <= 3.5.1 unauthenticated PHP object injection (Guzzle FileCookieJar gadget) to… | `Python` |
| [`CVE-2026-121684`](https://github.com/im0xfay/CVE-2026-121684) | Soledad WordPress theme <= 8.7.7 unauthenticated shortcode-allowlist bypass leading to path-t… | `Python` |
| [`CVE-2026-68982`](https://github.com/im0xfay/CVE-2026-68982) | Apache Airflow CeleryExecutor unauthenticated callback RCE (poC + lab + analysis) | `Python` |
| [`CVE-2026-125855`](https://github.com/im0xfay/CVE-2026-125855) | ELEX WordPress HelpDesk & Customer Ticketing System <= 3.3.9 — unauthenticated PHP Object Inj… | `Python` |
| [`CVE-2026-126173`](https://github.com/im0xfay/CVE-2026-126173) | AutomatorWP Pro Webhooks add-on <= 1.4.4 unauthenticated arbitrary user password reset -> acc… | `PHP` |
| [`CVE-2026-119077`](https://github.com/im0xfay/CVE-2026-119077) | ELEX HelpDesk & Customer Support Ticket System <= 3.3.9: unauthenticated PHP object injection… | `Python` |
| [`MEGAPACK`](https://github.com/im0xfay/MEGAPACK) | Unified multi-CVE scanner & exploiter — 52 modules for Joomla Core, Joomla Extensions and Wor… | `Python` |
| [`CVE-ARFORMS`](https://github.com/im0xfay/CVE-ARFORMS) | ARForms unauth file upload → RCE PoCs (CVE-2026-111190 / 12424 / 12427) — ARForms 7.x + 6.x,… | `Python` |
| [`CVE-2026-126537`](https://github.com/im0xfay/CVE-2026-126537) | Ninja Forms File Uploads <= 3.3.36: unauthenticated arbitrary file deletion/read via files[].… | `Hack` |
| [`gh-achievements`](https://github.com/im0xfay/gh-achievements) | Catatan & dokumentasi GitHub Achievements | `Python` |
| [`CWP2SHELL`](https://github.com/im0xfay/CWP2SHELL) | Control Web Panel < 1.29 — 10-CVE chain: unauth module dispatch -> hosting RCE -> loopback AP… | `Python` |
| [`CVE-2026-89324`](https://github.com/im0xfay/CVE-2026-89324) | Basel Post Types ≤ 1.18 unauthenticated auth bypass (forged Opauth callback → admin takeover)… | `Python` |
| [`CVE-2026-110468-110469-WIDZIALNI`](https://github.com/im0xfay/CVE-2026-110468-110469-WIDZIALNI) | / CVE-2026-110469 — WidzialniCMS < 2.5 unauthenticated arbitrary file upload → RCE. Tool, lab… | `Python` |
| [`CVE-2026-118423`](https://github.com/im0xfay/CVE-2026-118423) | WP Libre Form <= 1.5.0.1 unauthenticated file upload to RCE (PoC, lab-verified) | `Python` |

</details>

> Each public repo ships the **tool, the lab, the research notes and the report** — not just a PoC.
> Hosts, credentials and target identifiers are redacted; request/response evidence is verbatim.

---

## `// NOTES` — where the honest answer was *not* the advisory's answer

| CVE | Advisory claim | What the source showed |
|---|---|---|
| CVE-2026-56290 | unauth upload → RCE | Write is real, code execution is not: `pathinfo(..., PATHINFO_FILENAME) . '.css'` forces the `.css` suffix, so `fbi.php` lands as `fbi.css` |
| CVE-2026-48939 | unauth upload → RCE | `InputFilter::isSafeFile()` rejects the forbidden extension list, `<?php` / `<?` in content and the phar stub — every upload path neutralised |
| CVE-2026-35222 | com_tags SQLi, CVSS 9.8 | `TagModel.php` unchanged across six tags; `filter_fields` is a closed list and `filter_order_Dir` accepts only `ASC`/`DESC`/empty |
| CVE-2026-142142 | unauth placeholder → RCE | Source-valid and lab-fired (`uid=33`), but on a 944-host pool every public sink lacked the global placeholder — reported as a negative with the per-host reason |

Reporting a negative result is still reporting. *"It cannot be exploited"* is a finding.

---

## `// CONTACT`

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-im0xfay-6A0572?style=for-the-badge&logo=github&logoColor=C084FC&labelColor=0a0007)](https://github.com/im0xfay)
[![Telegram](https://img.shields.io/badge/Telegram-@im0xfay-6A0572?style=for-the-badge&logo=telegram&logoColor=C084FC&labelColor=0a0007)](https://t.me/im0xfay)

</div>

---

<div align="center">

<a href="https://github.com/im0xfay">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2b0a3e,50:6A0572,100:0a0007&height=110&width=1200&section=footer&text=%F0%9D%94%90%F0%9D%94%AC%F0%9D%94%AF%20%E2%80%A2%20im0xfay&fontSize=26&fontColor=C084FC&fontAlignY=62" alt="footer"/>
</a>

*All research is conducted under authorisation — own systems, isolated labs, or written engagement
scope. Published tooling is for authorised security testing only.*

> *not everyone deserves a seat at my table. Some are better on the floor*

</div>
