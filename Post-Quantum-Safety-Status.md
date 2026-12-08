# Post-Quantum Safety Status: Major Companies and Services

**Authored by David A. Johnston**

*Version 0.1, 8 December 2026. Companion to "Agentic First Cybersecurity For A Post Super Intelligence World" (SmartAgentProtocol/AgenticCyberSecurity).*

---

## Premise

> A Super Intelligence that wants to harm you does not need to break your encryption in real time. It needs patience: data harvested today is decrypted on the schedule of whoever holds it, once the capability arrives. Post-quantum safety is therefore a Super Intelligence-safety vector, not merely a quantum-computing vector: the same harvest-now-decrypt-later exposure that a future quantum computer exploits is an accelerant for any system that can accelerate cryptanalysis, and recent cryptanalytic discoveries responsibly disclosed by frontier AI labs have made that connection concrete.
>
> This list tracks the post-quantum deployment status of the major companies and services, so that individuals and organizations can see where their data is protected and where it is exposed. **Verify, do not assume:** statuses are snapshots, every claim was either live-tested or sourced from the company's own publication, and everything will drift.

**Method legend:**

- **Live-tested** = we connected to the service on the stated date and recorded the key-exchange algorithm actually negotiated (hybrid X25519+ML-KEM offered; result observed).
- **Published** = the company's own announcement or documentation, with date.
- **Independent scan** = a published third-party survey of TLS key exchange at scale.

---

## The summary table

| Company / Service | Post-quantum status | Method | As of |
|---|---|---|---|
| **Signal** (messaging) | Full: PQXDH key agreement (Sept 2023) + SPQR post-quantum ratchet (Oct 2025) | Published (Signal blog) | Dec 2026 |
| **Apple iMessage** (messaging) | Full: PQ3 protocol, initial + ongoing rekeying, formally verified (iOS 17.4+) | Published (Apple Security Research, Feb 2024) | Dec 2026 |
| **Apple** (web, iCloud endpoints) | Protected: apple.com and icloud.com negotiate hybrid X25519MLKEM768; PQ-by-default rolling out with iOS/iPadOS/macOS 26 (Oct 2025) | Live-tested Dec 4, 2026 + published | Dec 2026 |
| **Google Gmail / Docs / Drive / accounts / search** | Protected: all endpoints negotiate hybrid X25519MLKEM768; server-side PQ since 2023; also offers pure-ML-KEM option | Live-tested Dec 4, 2026 | Dec 2026 |
| **Google Chrome** (browser) | Protected: PQ by default on desktop since March 2024, Android since November 2024 | Published (Chromium; Cloudflare timeline) | Dec 2026 |
| **Mozilla Firefox** (browser) | Protected: PQ by default on desktop since November 2024 | Published (Cloudflare timeline) | Dec 2026 |
| **Apple Safari** (browser) | Protected: rolling out by default with iOS/iPadOS/macOS 26 (Oct 2025) | Published (Cloudflare timeline) | Dec 2026 |
| **Microsoft Edge** (browser) | Protected: inherits Chromium PQ support | Published | Dec 2026 |
| **Amazon / AWS / CloudFront** | Protected: PQ by default on CloudFront since Sept 2025; two hybrid algorithms offered; #2 provider of PQ-protected sites | Live-tested Dec 4, 2026 + independent scan | Dec 2026 |
| **Cloudflare** (network/CDN) | Protected: server-side PQ by default since 2022; fronts ~78% of PQ-protected web | Published + independent scan | Dec 2026 |
| **Dropbox** | Protected: web endpoint negotiates hybrid PQ | Live-tested Dec 4, 2026 | Dec 2026 |
| **Zoom** | Protected: web endpoint negotiates hybrid PQ | Live-tested Dec 4, 2026 | Dec 2026 |
| **Reddit** | Protected: web endpoint negotiates hybrid PQ | Live-tested Dec 4, 2026 | Dec 2026 |
| **X (Twitter)** | Protected: web endpoint negotiates hybrid PQ | Live-tested Dec 4, 2026 | Dec 2026 |
| **OpenAI** | Protected: web endpoints negotiate hybrid PQ | Live-tested Dec 4, 2026 | Dec 2026 |
| **Anthropic** | Protected: web endpoints negotiate hybrid PQ | Live-tested Dec 4, 2026 | Dec 2026 |
| **Fastly** (CDN) | Protected: rolling out since April 2025, enabled by default | Published + independent scan (Sept 2025) | Dec 2026 |
| **1Password** (password vault) | Protected: hybrid PQ TLS across first-party clients; PQ on web app | Published (1Password) | Dec 2026 |
| **Proton Mail** (email) | Partial: post-quantum encryption shipped 2026 but **opt-in per account**; existing accounts must enable it in settings and generate new keys | Published (Proton) | Dec 2026 |
| **Supabase** (platform) | Protected: supabase.com negotiates X25519MLKEM768, readiness 100/100 | Independent scan (Nov 2026) | Dec 2026 |
| **GitHub** (web interface) | Gap: web endpoints did not negotiate hybrid PQ in live test (fell back to classical X25519) | Live-tested Dec 4, 2026 | Dec 2026 |
| **GitHub** (SSH access) | Protected: PQ key exchange supported (mlkem768x25519-sha256, OpenSSH 9.9+ clients) | Published (GitHub blog) | Dec 2026 |
| **Microsoft www.microsoft.com** (marketing) | Protected: negotiates hybrid PQ | Live-tested Dec 4, 2026 | Dec 2026 |
| **Microsoft 365 / Office / Outlook / OneDrive / account login** | **Gap: the largest consumer-facing exposure found.** office.com, login.microsoftonline.com, onedrive.live.com, m365.cloud.microsoft all fell back to classical-only key agreement (P-384/P-521 curves) in live tests. Rollout in progress across Azure; consumer endpoints pending | Live-tested Dec 4, 2026 | Dec 2026 |
| **WhatsApp** (messaging) | Gap: no announced post-quantum key exchange for chats; E2E via classical Signal protocol since 2016. Meta's April 2026 PQ migration post covers internal infrastructure only, not chats | Published absence (Meta; trackers) | Dec 2026 |
| **Telegram** (messaging) | **Weakest of the majors:** ordinary chats not end-to-end encrypted; opt-in secret chats use classical 2048-bit Diffie-Hellman; no PQ in documentation | Published (Telegram API docs) | Dec 2026 |
| **Proton Drive** (storage) | Partial: PQ on roadmap (late 2026), not broadly confirmed shipped; layer client-side AES-256 until verified | Published/tracker | Dec 2026 |
| **Tailscale / WireGuard-class VPNs** | Partial: ML-KEM cannot be used directly in the WireGuard handshake; layer application-level encryption; watch Rosenpass-class upgrades | Published (Tailscale docs) | Dec 2026 |
| **Akamai** (CDN) | Partial: client-to-edge PQ available since Aug 2025, opt-in (default planned Q1 2026) | Published + independent scan | Dec 2026 |
| **Ethereum / Base** (blockchain) | Gap: ECDSA signatures quantum-vulnerable; EF PQC team formed Jan 2026, hash-based validator signatures in development, full protection targeted ~2029; never-transacted wallets hold strongest migration posture | Published (ethereum.org) | Dec 2026 |
| **Bitcoin** (blockchain) | Gap: ECDSA quantum-vulnerable; decentralized, so no single roadmap; PQ signature proposals exist | Published (trackers) | Dec 2026 |
| **Hardware / firmware roots of trust** | Varies: NSA advisory flags firmware signatures and hardware roots of trust as the priority surface; must be specified before production (impossible to update after acquisition) | NSA advisory (Dec 2026) | Dec 2026 |

---

## The internet-level picture

- **Clients (browsers/OSes): effectively done.** All major browsers and Apple operating systems negotiate PQ by default. If software updates automatically, the client half is handled.
- **Servers: about 41% of the top one million domains** (Feb 2026 independent scan, up from 28% in March 2025), concentrated in Cloudflare (78% of PQ-protected sites), AWS, Fastly, and Google. The long tail is the remaining work.
- **Overall: over 50% of human-initiated web traffic** is PQ-protected against harvest-now-decrypt-later (Cloudflare Radar, October 2025 milestone).

---

## What this list means for Super Intelligence safety

The connection between post-quantum safety and Super Intelligence safety runs three ways:

1. **Cryptanalysis acceleration.** Recent discoveries responsibly disclosed by frontier AI labs show that AI can accelerate the analysis of cryptographic systems. A system that shortens the time to break classical cryptography shortens the time to decrypt everything harvested before the transition completes.
2. **The authoring surface.** The same AI systems that accelerate cryptanalysis write the code that implements our cryptography. An implementation bug in a PQ library (see KyberSlash) is a supply-chain problem in cognition: the code must be audited and verified (see the parent specification, Part IV).
3. **The defense surface.** PQ migration is itself a monitoring and maintenance workload at machine speed; it is one of the canonical use cases for governed AI defense operations (parent specification, Part XI).

---

## How this list is maintained

Statuses drift monthly: services ship PQ support in stages, opt-in toggles appear quietly, and yesterday's roadmap item becomes today's shipped feature. The method that produced the live-tested rows (offering the hybrid X25519+ML-KEM group in a TLS handshake and recording what was negotiated) is repeatable by anyone with OpenSSL 3.5+ or 4.x, and by any AI agent. Recommended cadence: re-verify quarterly, update the table, and version the file.

**Contributions welcome:** open an issue or pull request with a live handshake result or a company publication link, and the table will be updated with method and date noted.

---

David A. Johnston

*This file is part of the Agentic First Cybersecurity For A Post Super Intelligence World project and follows the versioning of that specification.*
