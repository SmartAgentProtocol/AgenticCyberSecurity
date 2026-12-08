# A Practical Guide To AI Alignment

### How To Align A Super Intelligence To Human Intent

**Authored by David A. Johnston**

*Version 0.2, 8 December 2026. Companion to "Agentic First Cybersecurity For A Post Super Intelligence World" (SmartAgentProtocol/AgenticCyberSecurity).*

---

## Premise

> Aligning AI is not only a research problem about future systems. It is a present-tense engineering problem about the systems already writing our software, running our infrastructure, and defending our networks. An AI system is aligned when its actions are verifiably traceable to an accountable human decision, its outputs are verified before they are trusted, and its power is distributed so that no single actor, human or machine, can introduce an undetectable, uncontained change.
>
> This guide distills the alignment-relevant recommendations of the parent technical specification into one practical list. Every item is implementable today with existing technology.

---

## The Top 10

1. **Root every decision in a biometrically anchored human authority.** Hardware-bound keys gated by live biometric verification; the key never leaves hardware, the biometric never leaves the device (Part II).
2. **Sign intent, not just code.** Before any Tier-1 change, the approving human signs a structured intent manifest (what, why, threat model, what it must not do) hashed to the exact diff it authorizes (Part II).
3. **Treat all code as untrusted, regardless of author; auditing is the primary function.** No trusted-SI tier, no trusted-human bypass; identical mechanical gates for everyone. Provenance is forensics metadata, not a security control: who wrote code never buys it trust; verification is what admits it (Part III).
4. **Audit the diff, inherit the attestation.** Third-party and open-source code is verified by auditing the source diff from the last attested version (including build scripts and packaging), and by consuming signed audit attestations from independent third-party audit bureaus published to the public registry, so no organization audits the world alone (Part IV, 3.6-3.7).
5. **Cross-audit with at least three models from three different labs and architectures; at least one auditor must be open weights/open source.** Audits are adversarial, not confirmatory; auditor independence is enforced mechanically (Part IV). The gold standard for trustworthy computation is formal verification: prove what the code does, with SI accelerating the proofs; and heterogeneous hardware quorums (AMD/Intel/Arm-class) execute the most critical computations to relieve hardware-bug risk (Part IV, 3.8-3.9).
6. **Migrate to post-quantum cryptography via hybrid deployment; the NSA advisory makes it directive-grade urgent.** Hybrid composition (classical + post-quantum, both must be broken) is the industry-standard migration path, the one Signal pioneered with PQXDH (X25519 + ML-KEM) and every major TLS deployment has followed. New Tier-1 builds ship hybrid on the finalized NIST standards (FIPS 203 ML-KEM, FIPS 204 ML-DSA, FIPS 205 SLH-DSA as backup); the classical side keeps covering today's attacks while the PQ side covers the quantum horizon. Legacy classical-only crypto runs only in transition mode with published sunset dates (Part XI, 11.4).
7. **Run a standing 24/7/365 SI cyber defense operation.** Dedicated inference and agentic coding watch the estate around the clock, with defenders that are themselves monitored, audited, and scoped as tightly as any other agent (Part XI).
8. **Design incentives that reward good actors.** Make honest behavior the most resource-efficient strategy: on-chain reputation, capped resources per agent, and spend/rate limits so misbehavior earns less than cooperation (Part X).
9. **Fund security review capacity as a budget line.** Reviewer time and tooling must scale with generation volume; the review skip is the attacker's business model (Part VIII).
10. **Keep SI power distributed and plural.** Many competing SI systems from many providers, none holding concentrated authority or pooled resources. Freedom is the distribution of power; despotism is its concentration (Part X).



## Table of Contents

- [Part I: The Threat Model, What Actually Changes](#part-i-the-threat-model-what-actually-changes)
- [Part II: Rooting Intent, Biometrically Anchored, Key-Controlled Human Authority](#part-ii-rooting-intent-biometrically-anchored-key-controlled-human-authority)
- [Part III: Foundational Principles](#part-iii-foundational-principles)
- [Part IV: The Code Pipeline, Generating, Reviewing, and Merging](#part-iv-the-code-pipeline-generating-reviewing-and-merging)
- [Part V: Supply Chain, Where Modern Attacks Actually Land](#part-v-supply-chain-where-modern-attacks-actually-land)
- [Part VI: Runtime, Assume the Code Is Already Hostile](#part-vi-runtime-assume-the-code-is-already-hostile)
- [Part VII: Auditing Super Intelligence Itself](#part-vii-auditing-super-intelligence-itself)
- [Part VIII: Organizational and Cultural Layer](#part-viii-organizational-and-cultural-layer)
- [Part IX: Priority Order for a Rebuild (12-Month Program)](#part-ix-priority-order-for-a-rebuild-large-complex-multi-department-organization-12-month-program)
- [Part X: Decentralized Architecture and the Distribution of Power](#part-x-decentralized-architecture-and-the-distribution-of-power)
- [Part XI: Continuous SI Cyber Defense Operations (24/7/365)](#part-xi-continuous-si-cyber-defense-operations-247365)
- [Appendix: Full List of Recommendations](#appendix-full-list-of-recommendations)
- [Closing Note](#closing-note)

---

## The Full List of Recommendations

- **Root every decision in a biometrically anchored human authority.** Hardware-bound keys gated by live biometric verification; the key never leaves hardware, the biometric never leaves the device (Part II).
- **Sign intent, not just code.** Before any Tier-1 change, the approving human signs a structured intent manifest (what, why, threat model, what it must not do) hashed to the exact diff it authorizes (Part II).
- **Enforce a two-person biometric quorum for the highest-stakes actions.** Release signing, key ceremonies, kill-switch, and key rotation require two independent, biometric-verified humans with distinct keys (Part II).
- **Anchor the intent chain to a public blockchain.** Intent manifests become W3C Verifiable Credentials signed under signer DIDs; their hashes land on a public attestation registry (Ethereum/Base), giving a public, transparent, immutable, append-only record of who decided what, and when. Hash-only on-chain, detail off-chain; Merkle-batched for cost; revocations and quorum state on-chain (Part II, 2.6).
- **Treat all code as untrusted, regardless of author.** No trusted-SI tier, no trusted-human bypass; identical mechanical gates for everyone (Part III).
- **Verify behavior, not intent.** Tests, property-based checks, and formal methods prove what code does; author good faith proves nothing (Part III).
- **Apply least privilege to the SI first.** Agents get task-scoped, time-limited credentials, no production secrets, no default push access (Part III).
- **Build in defense in depth against your own tooling.** Assume the model, agent framework, auditor, or build node is compromised; no security claim may rest on one point of judgment (Part III).
- **Make every artifact transparent by construction.** Code, prompts, model versions, test results, and build logs recorded, tamper-evident, and independently verifiable (Part III).
- **Use open source as a security control.** Publish everything that is not a secret; outsider audit is the only scalable defense (Part III).
- **Engineer blast radius.** Compartmentalized services, short-lived credentials, staged rollouts, automatic rollback, spend caps, circuit breakers (Part III).
- **Pin and record every generation.** Model, prompt, context, and tool metadata stored as signed attestation metadata: the flight recorder for SI-written code (Part IV).
- **Segment SI context from secrets and production data.** Enforce by scanning and egress filtering, not policy documents; make secret leakage structurally impossible (Part IV).
- **Quarantine generated code at birth.** Staging area only; never direct to protected branches, production data, or unneeded network access (Part IV).
- **Generate tests independently of the code.** A different model or human derives tests from the specification; gate on mutation-kill rate (Part IV).
- **Treat all code as untrusted, regardless of author; auditing is the primary function.** Provenance is forensics metadata, not a security control; verification is what admits code (Part III).
- **Audit the diff, inherit the attestation.** Third-party and open-source code is verified by auditing the source diff from the last attested version, including build scripts and packaging, with verified ancestry per version (Part IV, 3.6).
- **Federate verification through third-party audit bureaus.** Independent bureaus publish signed, on-chain audit attestations (package, diff range, audit models, coverage, findings) that downstream consumers inherit and verify (Part IV, 3.7).
- **Formal verification is the gold standard.** Tier-1 cores get formal specs and machine-checked proofs now, with SI accelerating proofs and proof-auditing; verified compilation is the roadmap destination (Part IV, 3.8).
- **Heterogeneous hardware quorums for the highest assurance.** Execute the most critical computations on replicas across distinct hardware architectures (AMD/Intel/Arm-class) and treat divergence as a first-class alarm (Part IV, 3.9).
- **Publisher attestation and code signing: forensics, not admission.** Publisher identity regimes (code-signing certificates, notarization, app-store verification) are recorded as provenance and complied with as table stakes; behavioral verification, not identity paperwork, admits code. Heavyweight attestation that suppresses small-publisher participation shrinks the audited commons (Part V, 4.1.1).
- **Verifiable-build proofs (roadmap).** Succinct proofs that an artifact was produced from given source by a given toolchain, checkable cheaply on weak hardware; published to the attestation registry; anticipated in the architecture even though not yet deployable at commodity scale (Part V, 4.2).
- **Proportion human gates to blast radius.** Tier 1: two human sign-offs plus formal methods; Tier 2: one sign-off plus cross-audit; Tier 3: automated gates. No self-merge, enforced by branch protection (Part IV).
- **Anchor merge and release decisions on-chain.** Signed commit attestations and approval quorums for every Tier-1 merge go to the public attestation registry; releases carry a blockchain-anchored ledger back to the signing human (Parts IV, V).
- **Discipline the dependency supply chain.** Vetted allowlist with quarantine dormancy, internal registry mirror to kill slopsquatting, hash-pinned lockfiles, takeover-signal alerts (Part V).
- **Guarantee build integrity.** Hermetic reproducible builds, SLSA provenance attestation (on-chain anchored), offline hardware-backed signing keys, mirrored dependencies and model weights (Part V).
- **Secure the model and prompt supply chain.** Pin model weights by hash; version, review, and sign prompt templates; vet and permission-scope every agent tool or skill (Part V).
- **Assume runtime is already hostile.** Sandbox by default; deny-by-default egress with per-service allowlists; short-lived broker-issued credentials only (Part VI).
- **Monitor behavior, not signatures.** Per-service baselines with deviation alerts; honeytokens in production and source; immutable off-box audit logs with running hash chains anchored on-chain at fixed intervals (Part VI).
- **Deploy progressively with automatic rollback.** Canary to 1% to 10% to full with health-based rollback; tested kill-switch; shadow-mode feature flags (Part VI).
- **Audit the SI itself.** Red-team authoring agents for steerability; probe auditors for social engineering; run periodic canary-bait drills and measure catch rate like an SLA (Part VII).
- **Govern model usage.** A model provenance register with approved versions and weaknesses; mandatory lab/architecture diversity across author, auditors, and test generator; pre-written incident playbooks for misaligned code in production (Part VII).
- **Fund security review capacity as a budget line.** Reviewer time must scale with generation volume; the review skip is the attacker's business model (Part VIII).
- **Run blameless postmortems with artifact forensics and quarterly adversarial exercises.** Red team attacks the scenarios in this document; findings feed the roadmap (Part VIII).
- **Disclose and audit externally.** Public bug bounty plus an annual independent audit of security-critical components (Part VIII).
- **Minimize what must be trusted and rehearse recovery.** Small, formal, heavily audited trusted cores; restore-tested backups; drilled key-compromise and agent-exfiltration playbooks (Part VIII).
- **Sequence the rollout by dependency.** Large multi-department organization, 12-month program: Month 0-1 program office, risk-tier map, gate catalog ratified as policy, procurement pre-aligned. Months 1-2: immediate exposure reduction on Tier-1 (branch protection, secrets scanning, egress, quarantine, hashed lockfiles). Months 2-4: attestation registry live and anchoring, flight recorder, cross-audit live (two-model first, three-model building), Tier-1 human gates. Months 4-6: reproducible builds, offline signing ceremonies, credential broker, canary rollouts, honeytokens, three-model gate mandatory. Months 6-9: independent test generation, anomaly baselines, red team and canary-bait drills, provenance register, Tier-2 cascade wave, fleet audit-log anchoring. Months 9-12: on-chain revocation/quorum registry, biometric key issuance and intent-manifest signing org-wide, external audit, Tier-3 cascade, TCB shrinkage start (Part IX).
- **Prefer decentralized architecture; eliminate central honeypots.** No centralized monopoly service may hold the keys, credentials, or data of billions; users hold their own keys and transact peer to peer. A central point of failure that can lose everyone's assets at once is the design to avoid (Part X, from the 2016 strong-SI essay).
- **Design incentives that reward good actors.** Make honest behavior the most resource-efficient strategy: on-chain reputation, capped resources per agent, and spend/rate limits so misbehavior earns less than cooperation (Part X).
- **Keep SI power distributed and plural.** Many competing SI systems from many providers, none holding concentrated authority or pooled resources; each agent accesses only the resources its individual principal provisioned. Freedom is the distribution of power; despotism is its concentration (Part X).
- **Bind personal agents to the individual.** Every personal SI acts under its human's own key, on their data, attributable to their signed intent; adopt sovereignty early, because the gap between the technology-enabled and everyone else compounds (Part X).
- **Run a standing 24/7/365 SI cyber defense operation.** Dedicated inference and agentic coding watch the estate around the clock: continuous dependency vulnerability ingestion, crypto-agility with pre-planned algorithm migrations, SI-accelerated patch verification and incident response, and defenders that are monitored, audited, and scoped as tightly as any other agent (Part XI).
- **Migrate to post-quantum cryptography via hybrid deployment; the NSA advisory makes it directive-grade urgent.** Hybrid composition (classical + post-quantum, both must be broken) is the industry-standard migration path, the one Signal pioneered with PQXDH (X25519 + ML-KEM) and every major TLS deployment has followed. New Tier-1 builds ship hybrid on the finalized NIST standards: FIPS 203 (ML-KEM) for general encryption, FIPS 204 (ML-DSA) for digital signatures, FIPS 205 (SLH-DSA) as the hash-based backup signature method; the classical side keeps covering today's attacks while the PQ side covers the quantum horizon. Legacy classical-only crypto runs only in transition mode with published sunset dates. Follow the NSA "Immediate Actions to Push Toward Post-Quantum" advisory sequence: inventory dependencies, assess risk, triage and implement; specify PQC requirements in every acquisition; prioritize firmware signatures and hardware roots of trust. The threat is compounded: frontier SI lab discoveries have impacted some deployed cryptographic systems, and adversaries are harvesting encrypted data today for decryption tomorrow (Part XI, 11.4).


---

---

## Closing Note

The alignment frame and the security frame converge on the same design: anchored human intent at the origin, verified behavior in the middle, contained execution at the end, and a public, append-only record across all of it. Replace trust with evidence at every layer, and make every consequential decision traceable to a verifiable human.

David A. Johnston
