---
title: Joel Larsson
description: Senior SRE and Infrastructure Automation Engineer
---

# Joel Larsson

## Senior SRE and Infrastructure Automation Engineer

**In plain English:** Whether you need a stubborn computer or network fixed for good,
annoying daily steps (like MFA codes, file lookups, or repetitive Outlook/SharePoint work)
turned into one click, or private tools built strictly for your own machines — I find the
real root cause and build clean, subscription-free solutions.

I bring nearly 20 years of professional IT experience across enterprise consulting,
managed services, legal, healthcare, and research environments — diagnosing and
automating across endpoint, identity, network, operating system, and hardware boundaries.

**Sweden | Open to global remote and contract opportunities | Swedish and English**

[Case Studies](./case-studies/) |
[Projects](./projects/) |
[View resume](./resume/) |
[GitHub](https://github.com/autom8edIT) |
[LinkedIn](https://www.linkedin.com/in/joel-larsson-562a3121) |
[Email](mailto:joel.larsson@autom8ed.me)

<div class="top-controls">
  <a class="lang-toggle" href="/sv/" hreflang="sv" lang="sv" aria-label="Byt till svenska">Svenska</a>
  <button type="button" class="theme-toggle" data-theme-toggle aria-pressed="false">Flashbang mode</button>
</div>
<script src="/assets/js/theme.js" defer></script>

---

## Featured Case Studies, Approved Products &amp; Visual Projects

Real evidence, raw captures, and working tools — no slideware:

- **[GodBrain Workspace — Local Visual AI Memory &amp; Self-Populating Knowledge Base](./workspace/)** — Browser-based visual RAG &amp; OneNote replacement with 7 isolated shelves, interactive mind map, one-click Crown Golden Records, 0-GPU recall, and Old Glory dark theme.
- **[Private GPU Relay — Self-Hosted Vast.ai for Friends (EUR 3.50/mo)](./gpu/)** — Share a home RTX 4080 EXL3 27B model over HTTPS (`gpu.autom8ed.me`) with per-friend bearer keys, 0 open home ports, pure-Go SSRF/tool scrubbing, and fail-closed CS2 gaming auto-yield.
- **[GodBrain Lyrics Sync Studio — 1-Click Local AI Word-Level Lyrics Sync](./lyrics/)** ([Deep-Dive Case Study](./case-studies/lyrics-sync-studio/)) — Native Win32 per-app WASAPI capture + `htdemucs` vocals + `faster-whisper large-v3` alignment + Album/Artist switcher &amp; 1-click Unicode-safe Album ZIP export.
- **[Pocket Remote Control — Control Any PC From iOS &amp; Android ($0/mo)](./remote/)** — Old Glory Tailscale Serve mobile dashboard + one-tap SSH RustDesk wake for Windows, macOS, and Linux with zero subscriptions.
- **[Autom8ed Vault — Chrome Web Store Approved Extension](./mfa/)** ([Install on Chrome Web Store](https://chromewebstore.google.com/detail/hcgkcneciaephapjnpikeafoibdekphi)) — 100% local TOTP authenticator &amp; MFA autofill for Chrome/Brave with zero cloud sync or telemetry.
- **[Linux Without the Headache — Devuan 6 &amp; Private Servers ($0 Licensing)](./linux/)** — Plain-English guide to reviving older laptops, running private zero-license servers, and skipping forced reboots with clean systemd-free Linux.
- **[Reclaim11 — Deterministic Windows 11 Debloater, Latency Engine &amp; 0-VRAM Alt+Space Search](./reclaim11/)** — Typed `restore.json` rollback, BIOS WPBT/AI blocker, Intel hidden RSS recovery, offline WinPE kill-pass, and 50 automated tests.
- **[GodBrain Desk Palette — 0.0 MB VRAM Alt+Space NTFS Search &amp; Monitor Control](./search/)** — Native Win32/GDI `Alt+Space` launcher (~8–11 MB RAM, 0 MB VRAM) searching 1.24M+ files in ~44 ms via NTFS USN Journal, plus hardware DDC/CI monitor controls, SCM Services, error codes, SSH, and 0-GPU vault recall.
- **[Shared Local AI Memory &amp; C++ Kernel](./case-studies/shared-ai-memory/)** — Local MongoDB vault (Golden Records, Discussion Board, Research Shelves) that turns a local 27B model into a stateful partner and lets any cloud/local AI hot-swap mid-project.
- **[Z790 Apex Encore BIOS &amp; 6,721-Part Boardview](./case-studies/z790-bios-boardview/)** — Decrypting the factory `.fz` blueprint, disassembling UEFI modules, and matching a 1 mm phone photo to `SR104`.
- **[CS2 9800X3D: Core 0 vs. Process Lasso](./case-studies/cs2-core0-process-lasso/)** — 9 CapFrameX captures proving clean Core 0 exclusion boosts 0.01% lows `+14.9%` while Process Lasso spiked worst-frame latency `+70%`.
- **[Windows Bluetooth on the Raw HCI Wire](./case-studies/windows-bluetooth-hci/)** — Tapping `bthport.sys` ETW + `-35 dB` Wi-Fi RSSI diff to isolate JieLi slot contention and a loose antenna in 60 seconds.
- **[Remote Controlling Any Computer From Your Pocket ($0/mo)](./case-studies/pocket-remote-control/)** — Tailscale Serve dashboard + one-tap SSH RustDesk wake for Windows, macOS, and Linux from iOS or Android.
- **[De-Bloating Stock Brave via Native Policy](./case-studies/brave-policy-lockdown/)** — 23 curated official `brave.admx` registry keys that strip Web3/Wallet, Rewards, Leo AI, VPN, News, Talk, Tor, and telemetry on Windows Home or Pro without forking the browser.

**[Browse All Case Studies &rarr;](./case-studies/)** &middot; **[Browse Visual Project Showcase &rarr;](./projects/)**

---

## What I deliver

### Root-cause analysis across layers

I work from evidence rather than repair checklists: client symptoms, DNS and
routing, identity, services, operating-system state, logs, hardware, and the
application path. The goal is not merely to restore service, but to identify the
failed layer and prove that the repair worked.

### Infrastructure automation

I turn repeated operational work into bounded, observable automation using
PowerShell, Bash, Python, C/C++, Go, and Rust. I favor explicit inputs, dry-run or
preview stages, audit history, rollback, and post-change verification.

### Enterprise systems

My background includes Windows and Linux (including Devuan 6 Excalibur,
systemd-free) administration, macOS, Active Directory,
Microsoft 365, Entra ID, Intune, PKI, VMware, Hyper-V, DNS, DHCP, routing,
switching, VLANs, VPN, Wi-Fi, servers, storage, deployment, and endpoint
engineering.

### Applied AI for operations

I build local-first agent systems that retrieve operational knowledge, inspect a
host, propose bounded actions, and verify outcomes. The language model is a
replaceable reasoning component. Authorization, policy, execution, and audit stay
in deterministic code.

I have used ChatGPT since its public launch and continuously evaluate newly
released open-weight models from Hugging Face alongside GitHub Copilot Max and
SuperGrok. I compare them on real SRE investigations, repository-scale coding,
tool use, context retention, and verifier-backed implementation rather than on
chat impressions alone.

### CLI-first engineering

My primary interfaces are PowerShell and Bash, supported by Git, APIs, compilers,
tests, and repeatable scripts. I use graphical interfaces when they expose a
signal that is inherently visual; routine administration and engineering should
remain observable, reproducible, and automatable.

---

## Featured project: SREBrain

[SREBrain](https://github.com/autom8edIT/SREBrain) is a platform- and
model-agnostic project built to create the ultimate SRE agent. In this project,
"ultimate" is not an unqualified superlative; it is a public set of acceptance
criteria covering diagnosis, authorization, verification, rollback, evidence,
and platform support.

### Engineering problem

Traditional support tools inspect isolated components. Generic AI assistants can
produce plausible advice but usually lack trustworthy host evidence, controlled
execution, and a verifier. SREBrain separates the portable operational contract
from any one model, interface, or operating system.

### Design

```text
detect
    -> diagnose
    -> plan
    -> authorize
    -> apply
    -> verify
    -> record
```

### Current capabilities (v0.2)

- **Layered `X + Y = Z` diagnostics** across Windows (11 checks) and Linux (10 checks): `icmp-loopback`, `dns-self`, `nic-tcpip`, `wmi-health` / `systemd-health`, `wifi-bt-radio`, `failed-services`, `listeners`, `routes`, and `os`.
- **Allowlisted verified actions** (`dns-flush`, `service-recover`) with fail-closed postcondition checks and automatic rollback on failed verification.
- **Scoped execution leases** (`minutes` + `max-runs` caps) and a tamper-evident **SHA-256 hash-chained audit ledger** (`srebrain audit verify`).
- Zero shell construction from operator or model text; single static binary built from Go stdlib with Windows and Linux CI.

[Explore SREBrain](https://github.com/autom8edIT/SREBrain) &middot; [Read `X + Y = Z` Methodology](https://github.com/autom8edIT/SREBrain/blob/main/METHODOLOGY.md)

---

## Research lab: GodBrain

[GodBrain](https://github.com/usrname1git/GodBrain) is the Windows-first research
lab where the deeper closed-loop runtime, native C++ kernel, 0-VRAM Win32 Desk
Palette, local CPU Voice Assistant, and local model experiments are developed.

SREBrain extracts the portable, enterprise-safe operational contract — focused
on securing and verifying infrastructure rather than destructive host tweaks.

---

## Experience highlights

- Led 20-30 technicians in an AstraZeneca enterprise Windows deployment and data
  migration delivered directly with IBM (Sweden/UK) and Accenture.
- Participated in infrastructure work for a Swedish Tax Agency data-center
  project.
- Built Windows domains, networks, servers, VPNs, and Wi-Fi environments from
  zero for small and medium-sized organizations.
- Owned IT strategy and daily operations as the sole technical decision-maker for
  a law firm.
- Supported demanding legal, healthcare, research, and enterprise environments.
- Reported a reproducible
  [Microsoft Intelligent Terminal defect](https://github.com/microsoft/intelligent-terminal/issues/328)
  that the product team accepted as a priority issue.

---

## How I work

1. Establish the observable failure and its blast radius.
2. Identify the layer that can explain the evidence.
3. Run the smallest distinguishing probe.
4. Apply the least invasive reversible correction.
5. Verify the original symptom and dependent services.
6. Record the evidence so the next incident starts from known facts.

This is also how I build automation: the verifier is part of the feature, not an
afterthought.

---

## Contact

I am interested in senior SRE, infrastructure automation, Windows/Linux platform,
and reliability engineering roles that support remote work from Sweden.

- [Resume](./resume/)
- [GitHub](https://github.com/autom8edIT)
- [LinkedIn](https://www.linkedin.com/in/joel-larsson-562a3121)
- [joel.larsson@autom8ed.me](mailto:joel.larsson@autom8ed.me)

<!-- godbrain-project-showcase -->
[Explore the project showcase](./projects/) - Command Center, Reclaim11 and Remote Dashboard.
