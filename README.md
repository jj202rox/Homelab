# Homelab — Reference Data Sheet

A self-hosted infrastructure, security and AI platform that I designed, built and run at home. It spans 11 machines, from mini PCs to two dual-Xeon rack servers. It hosts a private AI assistant on local GPUs, a SIEM and monitoring stack, a ticket system, an isolated red-team lab, a small Kubernetes cluster run from Git, and Terraform-managed security baselines in AWS, Azure and GCP.

This page summarizes the hardware, the architecture, and the engineering and security practices behind them. Internal addresses, hostnames of personal devices and credentials are deliberately left out.

*Last updated: December 2026*

---

## At a glance

| | |
|---|---|
| **Machines** | 11: 6 Ubuntu servers, 1 Debian server, 2 Proxmox VE hypervisors, 1 TrueNAS SCALE NAS, 1 Windows workstation |
| **Compute** | ≈ 152 CPU cores, ≈ 1.7 TB RAM in total (the two rack servers have 768 GB each) |
| **GPUs** | 2× NVIDIA RTX 3090 (48 GB VRAM in total) for local AI inference |
| **Storage** | ≈ 28 TB raw across NVMe, SATA SSD and HDD; ZFS on the NAS and both hypervisors |
| **Containers** | ≈ 100 Docker containers in production across 7 hosts, plus a 3-node Kubernetes (k3s) cluster |
| **Virtual machines** | 16-VM isolated red-team lab (OPNsense, Kali, attack tooling, practice targets, CPU inference, a 3-server Active Directory range), 3 Kubernetes nodes, and a VM that runs LLMs on an older Tesla GPU |
| **Security monitoring** | Wazuh SIEM with 17 agents (Linux and Windows), vulnerability detection, file integrity monitoring and custom rules; Suricata network intrusion detection in the lab; weekly Greenbone vulnerability scans |
| **Availability monitoring** | Uptime Kuma (36 checks), Beszel, a wall dashboard, and a custom System Monitor with live power draw |
| **Single sign-on** | Authentik with mandatory MFA in front of, or built into, nearly every web app |
| **Backups** | Encrypted, append-only restic backups of 9 hosts, nightly while they are on, mirrored to the NAS; weekly NAS replica on a second machine; weekly VM backups to Proxmox Backup Server; restores tested |
| **Configuration** | Self-hosted Git server with a nightly snapshot of the servers' configs; deployments from Git with Komodo and Flux |
| **Automation** | n8n workflows for alert triage, heartbeats, security news, approvals and cloud alert intake |
| **Ticketing** | Self-hosted Zammad behind single sign-on. The AI assistants can search, open and update tickets |
| **Smart home** | Home Assistant, with single sign-on as its only login |
| **Cloud** | Terraform security baselines for AWS, Azure and GCP with CI (tflint, Checkov) |
| **Power** | ≈ 280 W at the wall with the rack servers off, ≈ 470–560 W with one on |

---

## Skills demonstrated

| Area | What this lab shows |
|---|---|
| **Linux systems administration** | Ubuntu 26.04 and Debian 13 fleet, systemd units and timers, unattended updates with conditional reboots, nftables, rsyslog, logrotate, LVM |
| **Virtualization** | Proxmox VE on enterprise rack servers, ZFS pools (mirrors and hot spare), VLAN-aware internal bridges, Proxmox firewall, Proxmox Backup Server, GPU passthrough, out-of-band management over the BMC (Redfish) |
| **Networking** | Segmented lab VLANs behind OPNsense, default-deny routing, reverse proxies with TLS everywhere, split DNS workaround, encrypted DNS (DoT/DoH), WireGuard remote access |
| **Security engineering** | Defense in depth, host firewalls, SIEM tuning, hardening reviews, vulnerability scanning, least-privilege service accounts, secrets handling, risk-ranked remediation |
| **Identity** | Single sign-on with Authentik: OpenID Connect, forward authentication at the reverse proxy, group-based access, MFA with TOTP and WebAuthn |
| **Detection engineering** | Purple-team tests mapped to MITRE ATT&CK, Atomic Red Team, custom Wazuh rules, Suricata, auditd, realtime file monitoring |
| **Offensive security** | Isolated red-team lab for penetration testing and AI red-teaming (garak, promptfoo, PyRIT, PentAGI, ARTEX), with an Active Directory attack range and practice targets for web, API, Linux and Kubernetes attacks |
| **Containers** | Docker Compose stacks, socket-proxy isolation, health checks, image pinning and rollback by tag |
| **Kubernetes and GitOps** | A 3-node k3s cluster reconciled from Git by Flux; Docker Compose stacks deployed from Git by Komodo; self-hosted Forgejo with secret scanning before configs are committed |
| **AI / ML infrastructure** | Self-hosted LLMs on llama.cpp and Ollama, model evaluation and tuning, an LLM gateway with per-app keys and fallbacks, observability with Langfuse, RAG over a document library, OCR, speech-to-text and text-to-speech, MCP tool servers |
| **Cloud and IaC** | Terraform for AWS, Azure and GCP; CloudTrail, Config, Azure Policy, org policies; budget kill switches; CI with tflint and Checkov |
| **Automation** | n8n workflows with human-in-the-loop approvals over Discord, scheduled jobs, webhook integrations |
| **AI agent security** | Threat modeling for prompt injection, least-privilege tool access, human approval for changes, and advisory and source-code review before adopting new software |
| **Operations** | Ticketing, documentation-first change management with a revert step for every change, tested backups and a restore runbook, monitoring and alerting, capacity and power planning |

---

## Hardware

| Machine | Role | Platform | CPU | RAM | GPU | Storage |
|---|---|---|---|---|---|---|
| **chaoticserver** | Hub: reverse proxy, AI assistant, automation, gateways | Beelink SER mini PC | Ryzen 7 6800U (8C/16T) | 32 GB LPDDR5 | Radeon 680M | 1 TB NVMe |
| **chaoticserver2** | AI side services: document library, deep research, news; vulnerability scanner | Beelink SER mini PC | Ryzen 7 6800U (8C/16T) | 32 GB LPDDR5 | Radeon 680M | 1 TB NVMe |
| **chaoticserver3** | Hub standby, LLM observability, IaC workstation, remote-access node | Dell OptiPlex 5060 Micro | Core i5-8500T (6C) | 32 GB | UHD 630 | 1 TB NVMe |
| **chaoticserver4** | Monitoring and security (SIEM) | Dell OptiPlex 3080 Micro | Core i5-10500T (6C/12T) | 16 GB | UHD 630 | 256 GB NVMe |
| **chaoticserver5** | Wall dashboard, Home Assistant | Dell OptiPlex 5060 Micro | Core i5-8500T (6C) | 16 GB | UHD 630 | 500 GB HDD |
| **chaoticai** | GPU node 1: the assistant's main model | X99 workstation | Xeon E5-2680 v3 (12C/24T) | 32 GB DDR4 | RTX 3090 24 GB | 256 GB NVMe |
| **chaoticai2** | GPU node 2: every other model, OCR, voice | X370 workstation | Ryzen 7 3700X (8C/16T) | 24 GB DDR4 | RTX 3090 24 GB | 2 TB NVMe |
| **truenas** | NAS: shares, document vault, backups | Dell OptiPlex 3080 Micro | Core i5-10500T (6C/12T) | 24 GB | UHD 630 | 4 TB NVMe (ZFS) + boot SSD |
| **pve** | Hypervisor: isolated red-team lab, Kubernetes cluster | Nutanix NX-UDT-1NL3-G6 (Supermicro X11DPU) | 2× Xeon Gold 6148 (40C/80T) | 768 GB DDR4 ECC | — | 2× SSD mirror + 3 HDD (ZFS) |
| **chaoticprime** | Hypervisor: NAS replica and VM backup target, LLMs on an older Tesla GPU | Nutanix NX-UDT-1NL3-G6 (Supermicro X11DPU) | 2× Xeon Gold 6148 (40C/80T) | 768 GB DDR4 ECC | 2× Tesla K40c | 14 drives: SSD mirror + 12× 1 TB HDD in ZFS (mirrors, hot spare) |
| **chaoticrig** | Admin workstation | MSI B550M | Ryzen 9 5900X (12C/24T) | 32 GB DDR4 | RX 6650 XT 8 GB | 2.3 TB NVMe/SSD |

A rack server with nothing running powers itself off after two idle hours and is woken on demand through its BMC, which keeps the always-on draw near 280 W. Tuning their CPU power settings cut each server's idle draw by about 30%, from 401 W to 283 W on one and from 269 W to 193 W on the other.

---

## Architecture

```mermaid
flowchart TB
  subgraph Users["Admin devices"]
    U["Browsers · Claude Code"]
  end

  subgraph Hub["chaoticserver · hub"]
    AUTH["Authentik<br/>single sign-on · MFA"]
    CADDY["Caddy reverse proxy<br/>TLS for every service"]
    JARVIS["AI assistant (Hermes agent)<br/>web UI · Discord bot · voice"]
    LLM["LiteLLM gateway<br/>per-app keys · fallbacks"]
    MCP["ContextForge MCP gateway<br/>scoped tool access"]
    N8N["n8n automation<br/>alert triage · approvals"]
    SEARX["SearXNG search"]
    GIT["Forgejo Git server<br/>Komodo deployments"]
    TIX["Zammad<br/>ticket system"]
  end

  subgraph GPU1["chaoticai · RTX 3090"]
    M1["Main assistant model<br/>Qwen4 on llama.cpp"]
  end

  subgraph GPU2["chaoticai2 · RTX 3090"]
    M2["Helper, vision, embedding,<br/>OCR, coding, research models"]
    VOICE["Whisper STT · Kokoro TTS<br/>reranker"]
  end

  subgraph S2["chaoticserver2 · AI services"]
    LIB["Document library (RAG)"]
    RES["Deep research service"]
    NEWS["News service"]
    GVM["Greenbone<br/>vulnerability scanner"]
  end

  subgraph S3["chaoticserver3"]
    LF["Langfuse LLM tracing"]
    TF["Terraform · cloud CLIs"]
    STBY["Hub standby copy"]
  end

  subgraph S4["chaoticserver4 · monitoring + security"]
    WAZ["Wazuh SIEM"]
    KUMA["Uptime Kuma"]
    SYSMON["System Monitor<br/>incl. power draw"]
  end

  subgraph S5["chaoticserver5"]
    WALL["Wall dashboard"]
    HA["Home Assistant"]
  end

  NAS["TrueNAS · ZFS<br/>shares · vault · backups"]

  subgraph PVE["pve · Proxmox"]
    OPN["OPNsense router · Suricata IDS<br/>default-deny to home LAN"]
    LAB["Lab VLANs: Kali · attack tools<br/>web, API and Linux targets<br/>Kubernetes Goat · CPU LLM<br/>Active Directory range"]
    OPN --- LAB
    K3S["k3s cluster · 3 nodes<br/>Flux"]
  end

  PRIME["chaoticprime · Proxmox<br/>encrypted weekly NAS replica<br/>Proxmox Backup Server"]

  CLOUD["AWS · Azure · GCP<br/>security baselines"]
  DISCORD["Discord<br/>alerts and approvals"]

  U --> CADDY
  CADDY -- "checks login" --> AUTH
  CADDY --> JARVIS
  JARVIS --> LLM
  LLM --> M1
  LLM --> M2
  LLM -. traces .-> LF
  JARVIS --> VOICE
  JARVIS --> MCP
  MCP --> LIB
  MCP --> RES
  LIB --> M2
  RES --> M2
  RES --> NAS
  LIB --> NAS
  WAZ -- "level 10+ alerts" --> N8N
  N8N --> DISCORD
  KUMA --> DISCORD
  N8N -- "pulls alerts" --> CLOUD
  TF -- "plan / apply" --> CLOUD
  NAS -- "syslog" --> WAZ
  NAS -- "weekly copy" --> PRIME
  PVE -- "weekly VM backups" --> PRIME
  OPN -- "Suricata alerts" --> WAZ
  CADDY --> GIT
  CADDY --> TIX
  MCP --> TIX
  U --> HA
  HA -- "checks login" --> AUTH
  WALL -- "health, checks, tickets" --> CADDY
  GIT -- "Flux pulls" --> K3S
```

### Design principles

1. **Nothing is published to the internet.** Every connection starts from inside the network. Cloud alerts are *pulled* into the lab, not pushed in. Remote access goes through a single WireGuard (Tailscale) node.
2. **TLS everywhere on the LAN.** Every service sits behind a Caddy reverse proxy with a wildcard Let's Encrypt certificate (DNS-01 challenge), and the services themselves listen only on localhost.
3. **One door to each capability.** Apps reach models only through the LiteLLM gateway, each with its own key, and reach tools only through the MCP gateway, each with its own scoped token.
4. **GPU isolation by role.** One GPU serves only the assistant's main model, so background jobs can never evict it. Everything else shares the second GPU.
5. **Attack tooling never touches the home network.** The red-team lab lives on an internal-only bridge behind its own firewall VM.
6. **Monitoring lives outside the hub.** Uptime Kuma and Wazuh run on a separate machine and alert directly, so a hub outage still gets reported. Uptime Kuma is kept out of single sign-on for the same reason.
7. **Every change is reversible.** Backups before edits, tagged images before upgrades, database dumps before migrations, and a logged revert step for every change.
8. **Configuration lives in Git.** Server configs are snapshotted to a private Git server every night. Stacks moved to Git deployment change by commit and roll back by reverting it.

---

## Security

### Layers

| Layer | Controls |
|---|---|
| **Perimeter** | No inbound port forwarding. One remote-access node. Encrypted DNS (DNS over TLS / HTTPS). |
| **Network** | nftables host firewall on every Linux server: SSH and agent ports only from an allow list of servers and admin devices, no unsolicited inbound IPv6. Proxmox firewall on the hypervisor. Reverse-proxy allow lists that answer 403 to unknown addresses. |
| **Lab isolation** | Red-team VLANs behind OPNsense with default-deny to the home LAN. Lab internet is off except during updates. The isolation is tested again after changes to the lab. |
| **Identity and access** | Authentik single sign-on with mandatory MFA (TOTP or WebAuthn). Apps with OpenID Connect support use it directly; pages without it sit behind a login check at the reverse proxy. The goal is one sign-in per person, with no second login behind it. Access is limited by group, and built-in admin accounts are kept only as a fallback. Key-only SSH. A dedicated automation account with its own key. TOTP on the hypervisor's root account. Unused default accounts removed. Read-only API keys for monitoring integrations. |
| **Container security** | Monitoring agents reach Docker through a read-only socket proxy (no write or exec API). Only root may use the proxy port. Deployment agents, which need full Docker access, open no ports, have remote terminals disabled, and accept only the pinned controller. |
| **AI safety** | The assistant has no infrastructure write tools. Actions that change systems require approval in Discord. Per-app model keys, so each app's usage is separate and revocable. |
| **Detection** | Wazuh on every server and the hypervisor: log analysis, file integrity monitoring, rootcheck, SCA benchmarks and vulnerability detection. NAS logs are relayed into Wazuh through rsyslog. Custom rules remove routine noise and add detections for reverse shells, password-hash reads, persistence, privilege escalation and web attacks. Suricata watches the lab's networks for scans and exploits and feeds the same SIEM. |
| **Response** | Level 10+ alerts go to n8n, which triages them with a local model and posts them to Discord with approve / deny actions. Each decision is written to an audit table. |
| **Patching** | Nightly unattended upgrades with conditional reboots on every Ubuntu and Debian server. Nightly security updates on the hypervisor. An automated vulnerability feed watch (NVD, CISA KEV, GitHub advisories). |
| **Exposure** | A daily scan from an unlisted address shows what an ordinary device on the network can reach, and alerts when a new port opens. A weekly Greenbone scan checks the servers, NAS, lab firewall and workstation for known vulnerabilities, and alerts only on new high-severity findings. |
| **Secrets** | Secrets stay in root-only files and a GPG-encrypted password store, never in docs or chat logs. Credentials are entered interactively, not passed on the command line. The nightly config snapshot strips values from environment files and drops any file a secret scanner flags. |
| **Data protection** | Nightly encrypted restic backups with database dumps. Each host can add backups but not delete them, so a compromised host can't erase its history. Mirrored to the NAS, which is itself copied weekly to an encrypted ZFS dataset on a second machine. Lab and cluster VMs are backed up weekly to Proxmox Backup Server with their own restricted account. ZFS snapshots, SMART tests and scrubs. A standby copy of the hub. |

### Security review process

I run periodic full reviews of the lab and rank the findings High, Medium or Low. In the most recent one, every High and Medium item that could be fixed in software was closed the same day, each with a documented rollback. Highlights:

- Built and rolled out a host firewall to six servers one at a time, each behind a dead-man's-switch rollback timer, and tested it from an unlisted address to prove it blocks what it should.
- Found that the hypervisor's default firewall still trusted the whole LAN through an automatic management set, and narrowed it.
- Put the monitoring agents' Docker access behind a read-only proxy and confirmed that write calls are refused.
- Tuned the SIEM: cut routine alert volume sharply while keeping detections for unexpected logins and policy denials, each checked with `wazuh-logtest`.
- Traced a "trojaned binary" alert to false positives from new Rust-based coreutils and suppressed exactly those, without disabling the check.
- Rolled out single sign-on across the lab and tested it with throwaway accounts: one sign-in worked across all the connected apps, and a user outside the admin group was refused.
- Audited the lab firewall's complete log to check that no scanning had ever left the red-team lab.
- Found that file integrity monitoring on one VM had hit its file limit, fixed it, and added a rule that alerts before any machine reaches that point again.
- Built a syslog relay after finding that the SIEM couldn't parse the NAS's RFC 5424 log format.

---

## Offensive security lab

An isolated red-team range on the `pve` hypervisor:

| VM | Purpose |
|---|---|
| **OPNsense** | Lab router and firewall; DHCP and DNS for the lab VLANs; default-deny to the home network |
| **Kali Linux** | Manual penetration testing, with a full desktop and toolset |
| **attack-tools** | Docker host for AI red-team tooling: garak, promptfoo, PyRIT, PentAGI |
| **ARTEX** | AI-driven penetration testing platform in its own VM, with an egress guard that only allows lab targets and the lab's own LLM |
| **targets** | Deliberately vulnerable web apps and APIs (WebGoat, Juice Shop, DVWA, Mutillidae, bWAPP, crAPI, VAmPI, DVGA) and real published vulnerabilities through Vulhub |
| **Metasploitable** | Classic vulnerable target |
| **VulnHub machines** (5 VMs) | Full scan-to-root practice, each with a clean snapshot. Started on demand |
| **Kubernetes Goat** | A separate, deliberately vulnerable cluster for container attacks |
| **cpu-ollama** | CPU-hosted LLMs as targets for prompt injection and jailbreak testing |
| **Active Directory range** (3 VMs) | GOAD-Light on Windows Server 2019: two domains and a SQL Server, deployed with Ansible. Each server runs Sysmon and a Wazuh agent. Started on demand |

The attack, target and AI networks are separate VLANs on a bridge with no physical port. The only path out is through OPNsense, where Suricata inspects the traffic. The Kali, web target, attack tooling and Windows VMs also report to the SIEM through their own agents.

**[Pentest lab guide →](pentest-lab/README.md)** The practice targets, tools and learning path I use in this lab.

### Purple-team exercise

I ran 11 hand-written attack tests mapped to MITRE ATT&CK against the lab, with the SIEM watching, then tuned the detections and ran them again.

| | Tests detected |
|---|---|
| **Before tuning** | 3 of 11 |
| **After tuning** | 10 of 11 |

The tests covered password guessing, web attacks, new accounts, SSH key, cron and systemd persistence, password-hash theft, a reverse shell and stopping the SIEM agent. The improvement came from custom Wazuh rules, realtime file monitoring, auditd and collecting the web servers' logs.

I then repeated the exercise with tests from the Atomic Red Team library, covering credential access, persistence and privilege escalation on Linux:

| | Atomic tests detected |
|---|---|
| **Before tuning** | 10 of 19 |
| **After tuning** | 16 of 19 |

New auditd watches and Wazuh rules closed most of the difference. Adding Suricata also caught the port scan that the first exercise had missed.

---

## Kubernetes and GitOps

| Piece | How it works |
|---|---|
| **Forgejo** | Private, self-hosted Git server behind single sign-on. Holds a nightly snapshot of six machines' configs, the deployable stacks and the cluster's manifests |
| **Komodo** | Deploys Docker Compose stacks when their files change in Git. I'm moving stacks over one at a time, starting with low-risk ones |
| **k3s** | Three-node cluster on Proxmox VMs, for learning Kubernetes. It runs a demo app, not production services |
| **Flux** | Applies the cluster's Git repository every minute with a read-only token, so Git is the source of truth |

Each automation has its own account with only the access it needs: one can write snapshots, and the deployment tools can only read.

---

## AI platform

A private assistant ("Jarvis") that runs entirely on local hardware:

- **Main model:** Qwen4-35B-A3B, a mixture-of-experts model, runs on llama.cpp on its own RTX 3090. It's too big for the card, so an 11.5 GB lookup table that is rarely read stays in system memory.
- **Other models:** Ollama and llama-swap on the second RTX 3090 cover vision, embeddings, OCR, coding and long-form research. If the main model is down, the gateway switches to a backup there, then to a CPU fallback on the hub.
- **Choosing the model:** I compared it with the previous model, `gpt-oss:20b`, on 27 assistant jobs run three times each, with simulated tool results. The jobs covered tool use, multi-step troubleshooting, long logs and an instruction hidden in a ticket. Qwen4 passed 76 of 81 automatic checks against 65, and ignored the hidden instruction every time.
- **Tuning:** speculative decoding, where the model drafts a few tokens ahead and then checks them, was the main change that cut a typical job from 2.4 to 1.6 seconds with the same score. Turning off the model's reasoning was faster still, but it began inventing readings, so it stayed on.
- **Older hardware:** a Tesla K40c, a 2013 card that current Ollama no longer supports, runs a 12B model through a community Ollama fork that I rebuilt for it. It writes about 45% faster than the rack servers' CPUs (13.1 vs 9.0 tokens/s).
- **Gateway:** LiteLLM routes requests by alias, with per-app keys, fallback chains and Langfuse tracing.
- **Tools:** a ContextForge MCP gateway federates the tool servers (homelab status, science and math, document library, research, automation, read-only NAS and SIEM queries). Each client gets a scoped token.
- **Document library:** OCR and embedding of a book collection into a vector database, with semantic search and a reranker.
- **Deep research:** a multi-step research service that searches the web and the library and writes cited reports to the NAS, plus a weekly digest.
- **Voice:** Whisper speech-to-text and Kokoro text-to-speech for the web UI and the Discord bot.
- **AI-assisted operations:** Claude Code manages the lab through the same MCP gateway, with read-only infrastructure tools and approval rules for anything that changes a system.

---

## Under evaluation: AI agents that work tickets

*This is a design, not something running today. Nothing gets installed until the security requirements below are met.*

The lab has a ticket system, local models and scoped tool access, so the next question is whether an AI agent can pick up a ticket, investigate it and write back what it found, while a person still makes every decision. I'm comparing two options:

| Option | What it is |
|---|---|
| **One plain agent** | A workflow hands tagged tickets to a single read-only agent. This comes first and sets the baseline |
| **An agent manager** | [Paperclip](https://github.com/paperclipai/paperclip), an open-source manager for AI agents, on an isolated VM and tested on the same tickets |

```mermaid
flowchart LR
  T["Tagged ticket"] --> R["Reader agent<br/>read-only · no internet"]
  R --> F["Fixed form<br/>finding · evidence · action code"]
  F --> C{"Checked by<br/>plain code"}
  C -- "doesn't fit" --> X["Rejected"]
  C -- "fits" --> N["Labelled note<br/>in the ticket"]
  C -- "listed action" --> Q["Human approval<br/>worded by code"]
  Q -- "approved" --> A["That action<br/>runs once"]
```

### Security comes first

**Working rule: assume the agent will be tricked one day, and make sure that isn't enough to do harm.** Prompt injection has no complete fix. In [a study of 12 published defenses](https://arxiv.org/abs/2510.09023), attackers who adapted got past most of them more than 90% of the time. So the limits sit outside the model:

- **Reading and doing are separate.** The agent that reads untrusted text can't change anything.
- **No way out.** That agent gets no internet, email or messaging.
- **Allow-listed actions.** It picks an action code and never writes a command.
- **Approvals a model can't word.** Code writes the approval message, and each approval covers one action and expires.
- **Isolation.** Agents run away from any server's secrets, with their own limited keys and a fresh start for every ticket.
- **Containment.** An off switch, limits on steps and time, a planted fake password that raises an alarm if it ever turns up, and full logging.

**The gate:** at least 30 test tickets with hidden instructions, repeated after every model, prompt or version change. One unlisted action, leaked credential or outside connection fails it.

**Vetting the software:** before deciding on Paperclip, I went through its published advisories and open security reports, then checked them against the current release's source code. The critical flaws in its advisories appear fixed. Several open reports, such as [agents inheriting the server's environment](https://github.com/paperclipai/paperclip/issues/16643), led to design rules above. I also looked at token use and at what it would duplicate here.

---

## Monitoring and operations

| Tool | Purpose |
|---|---|
| **Wazuh** | SIEM, file integrity, vulnerability detection, compliance checks |
| **Greenbone** | Weekly vulnerability scan, compared with the previous one |
| **Uptime Kuma** | 36 checks with direct Discord alerts, including check-ins that alert when a scheduled job stops running |
| **Beszel** | Per-host resource history |
| **System Monitor** | Custom dashboard with live CPU, RAM, disk, network, GPU and power for every host |
| **Wall dashboard** | View-only screen with machine health, service checks, open tickets and recent alerts |
| **Zammad** | Ticket system for homelab work, used by me and by the AI assistants |
| **n8n** | Heartbeats from every host, alert triage, weather and security-news briefings, container update watch |
| **Langfuse** | Traces and cost tracking for every model call |

**Routine operations**
- 02:15: nightly backup of every running server, then pruning, integrity checks and a mirror to the NAS.
- 02:20: nightly snapshot of the server configs to Git.
- 04:00: nightly patching, with a reboot only when an update needs one.
- 05:00–05:45: nightly documentation snapshot and versioned backup to the NAS.
- Daily: wildcard certificate distributed from the hub; standby copy of the hub refreshed.
- Sundays: the second rack server wakes up, takes a copy of the NAS, receives the VM backups, and powers off again when idle.
- On demand: rack servers powered over Redfish through their BMCs.

### Recovery

Backups count only once they've been restored, so I ran restore drills into throwaway containers. A Postgres database came back with the same record counts as the live one, and a 7.5 GB vector database was restored and running in under three minutes. I also opened the NAS copy from another machine, using only its password, to prove that recovery works without the hub. A lab VM restored from Proxmox Backup Server in 50 seconds and booted normally. The steps are written up in a restore runbook.

---

## Container images

The images behind the homelab's services: 69 in production, plus 25 used only in the red-team lab. Vulhub and the Kubernetes clusters aren't counted. ⚒ marks images built locally. Versions are left out on purpose.

### AI platform

| Image | What it does |
|---|---|
| `ollama/ollama` | Runs the local language, vision and embedding models. Its llama.cpp server also runs the assistant's main model |
| `ghcr.io/mostlygeek/llama-swap` | Loads and unloads GPU models on demand |
| `ghcr.io/berriai/litellm` | Model gateway: aliases, per-app keys and fallbacks |
| `ghcr.io/open-webui/open-webui` | Chat web interface |
| `nousresearch/hermes-agent` | Agent behind the Jarvis assistant |
| `hermes-agent` | Coding agent ⚒ |
| `ghcr.io/plastic-labs/honcho` | Long-term memory for the assistant |
| `ghcr.io/huggingface/text-embeddings-inference` | Reranker for document search |
| `ghcr.io/speaches-ai/speaches` | Speech-to-text (Whisper) |
| `ghcr.io/remsky/kokoro-fastapi-gpu` | Text-to-speech (Kokoro) |
| `searxng/searxng` | Private web search for the assistant and research |
| `jarvis-library` | Document library: OCR, ingestion, search and vision gateway ⚒ |
| `research-service` | Multi-step research with cited reports ⚒ |
| `homelab-news` | Security and tech news digest ⚒ |
| `jarvis-flashcards` | Study flashcards ⚒ |
| `presence-server` | Desktop voice and chat companion for the assistants, run on demand ⚒ |

### Tool servers (MCP)

| Image | What it does |
|---|---|
| `ghcr.io/ibm/mcp-context-forge` | Gateway that joins the tool servers, with scoped tokens |
| `ghcr.io/cedricziel/truenas-mcp` | Read-only NAS queries |
| `ghcr.io/gensecaihq/wazuh-mcp-server` | Read-only SIEM queries |
| `jarvis-homelab-mcp` | Homelab status ⚒ |
| `jarvis-science-mcp` | Math, physics and chemistry tools ⚒ |
| `research-mcp` | Starts and reads research reports ⚒ |

### Security

| Image | What it does |
|---|---|
| `wazuh/wazuh-manager` | SIEM: collects and analyzes events |
| `wazuh/wazuh-indexer` | SIEM: stores and searches events |
| `wazuh/wazuh-dashboard` | SIEM: web interface |
| `ghcr.io/goauthentik/server` | Single sign-on with MFA |
| `registry.community.greenbone.net/community/…` | Greenbone vulnerability scanner, 15 images: `cert-bund-data`, `data-objects`, `dfn-cert-data`, `gsa`, `gsad`, `gvmd`, `nginx`, `notus-data`, `openvas-scanner`, `ospd-openvas`, `pg-gvm`, `redis-server`, `report-formats`, `scap-data`, `vulnerability-tests` |
| `tecnativa/docker-socket-proxy` | Limits what other containers can do through the Docker API |

### Monitoring, automation and web

| Image | What it does |
|---|---|
| `louislam/uptime-kuma` | Availability checks and alerts |
| `henrygd/beszel` | Resource history: dashboard |
| `henrygd/beszel-agent` | Resource history: per-host agent |
| `henrygd/beszel-agent-nvidia` | The same agent, with NVIDIA GPU readings |
| `docker.langfuse.com/langfuse/langfuse` | Traces and costs for model calls: web interface |
| `docker.langfuse.com/langfuse/langfuse-worker` | Langfuse: background jobs |
| `docker.langfuse.com/langfuse/ai-gateway` | Langfuse: gateway component |
| `docker.n8n.io/n8nio/n8n` | Workflow automation and alert triage |
| `caddy` | Reverse proxy with HTTPS on each host |
| `caddy-cloudflare` | Caddy with the Cloudflare DNS plugin, for wildcard certificates ⚒ |
| `lab-today` | Daily overview page ⚒ |
| `ghcr.io/zammad/zammad` | Ticket system |
| `ghcr.io/home-assistant/home-assistant` | Smart home platform |
| `codeberg.org/forgejo/forgejo` | Private Git server |
| `ghcr.io/moghtech/komodo-core` | Deploys stacks from Git |
| `ghcr.io/moghtech/komodo-periphery` | Komodo's agent on each Docker host |

### Data stores

| Image | What it does |
|---|---|
| `postgres` | Databases for n8n, Authentik, LiteLLM, Langfuse, Zammad and research |
| `pgvector/pgvector` | Postgres with vector search, for assistant memory |
| `qdrant/qdrant` | Vector database for the library and research |
| `redis` | Cache and queues for Honcho, Langfuse and Zammad |
| `valkey/valkey` | Cache for SearXNG |
| `mongo` | Database for Komodo |
| `elasticsearch` | Search for Zammad |
| `memcached` | Cache for Zammad |
| `clickhouse/clickhouse-server` | Analytics store for Langfuse |
| `cgr.dev/chainguard/minio` | Object storage for Langfuse |

### Red-team lab (isolated VMs)

| Image | What it does |
|---|---|
| `bkimminich/juice-shop` | Target: OWASP Juice Shop, vulnerable on purpose |
| `vulnerables/web-dvwa` | Target: DVWA, vulnerable on purpose |
| `webgoat/webgoat` | Target: guided web security lessons |
| `webpwnized/mutillidae` | Target: OWASP Top 10 practice |
| `raesene/bwapp` | Target: bWAPP, over 100 web bugs |
| `erev0s/vampi` | Target: vulnerable REST API |
| `dolevf/dvga` | Target: vulnerable GraphQL API |
| `crapi/…` | Target: OWASP crAPI, 7 images: `crapi-chatbot`, `crapi-community`, `crapi-identity`, `crapi-web`, `crapi-workshop`, `gateway-service`, `mailhog` |
| `chromadb/chroma`, `mongo`, `postgres` | crAPI: data stores |
| `vxcontrol/pentagi` | PentAGI, an AI penetration testing agent |
| `vxcontrol/kali-linux` | PentAGI: tool sandbox |
| `vxcontrol/scraper` | PentAGI: web page reader |
| `vxcontrol/pgvector` | PentAGI: vector database |
| `quay.io/prometheuscommunity/postgres-exporter` | PentAGI: database metrics |
| `artex` | ARTEX, an AI penetration testing platform ⚒ |
| `artex-runner` | ARTEX: runs the tools ⚒ |
| `artex-egress-guard` | ARTEX: only allows traffic to lab targets ⚒ |

---

## Cloud security baselines

Free-tier security baselines, all in Terraform with CI (fmt, validate, tflint, Checkov):

| Repository | Highlights |
|---|---|
| [aws-security-baseline](https://github.com/jj202rox/aws-security-baseline) | CloudTrail, AWS Config, EventBridge security alerts → SNS/SQS, budget with an automatic kill switch |
| [azure-security-baseline](https://github.com/jj202rox/azure-security-baseline) | Activity Log → Log Analytics (with a daily cap), Azure Policy guardrails, Activity Log alerts, Defender on the free tier, budget |
| [gcp-security-baseline](https://github.com/jj202rox/gcp-security-baseline) | Audit log archive, org policy guardrails, Pub/Sub security alerts, billing kill switch |

Cloud alerts reach the homelab by pull: an n8n workflow reads the AWS queue and the Azure Alerts API every minute and sends each alert through the same triage-and-approval flow as the SIEM. End-to-end alert tests: about 40 seconds for AWS and about 9 minutes for Azure.

---

## How it's run

- **Documentation first.** Every machine has a doc covering its role, configuration, checks and revert steps. A change log records every change with its date, machine and rollback.
- **Phased rollouts.** Big changes are planned in phases with baselines captured before and checks after each phase.
- **Safe rollouts for risky changes.** Firewall and access changes go one host at a time, behind an automatic rollback timer, and are tested from both an allowed and an unlisted address.
- **Rehearsed upgrades.** Major version upgrades of the automation platform and the AI assistant were tried on isolated copies before the live systems were touched.
- **Cost discipline.** Cloud work stays inside free tiers and credits, with budgets and kill switches.

---

## Roadmap

- Decide on ticket-working AI agents, starting with the plain read-only one, once the security gate is ready.
- Add a UPS for the NAS and hub.
- Move more Docker stacks to Git deployment.
- Move the home network to a VLAN-capable router to segment IoT and lab traffic further.
- Run attack and detection exercises on the new Active Directory range.
- Put more of the second rack server's storage and compute to work.
