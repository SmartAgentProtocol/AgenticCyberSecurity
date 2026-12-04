# Agentic First Cybersecurity For A Post Super Intelligence World

**Authored by David A. Johnston** · *Reviewed by Tim Furey*

*With quotes from Ryan Lackey and from others who remain anonymous.*

---

## Premise

> The vast majority of the world's software will have to be re-written. The Agent writing your new code cannot be trusted. Not because it is malicious by default, but because it can be manipulated (third-party supply-chain pressure, prompt injection through its training or tooling context, subtle misalignment).
>
> Every recommendation below follows from treating SI-generated code the way cryptography treats attacker-controlled input: **never trusted, always verified, blast-radius contained by design.**

---

## The Top 10 Recommendations

1. **Root every decision in a biometrically anchored human authority.** Hardware-bound keys gated by live biometric verification; the key never leaves hardware, the biometric never leaves the device *(Part II)*.
2. **Sign intent, not just code.** Before any Tier-1 change, the approving human signs a structured intent manifest (what, why, threat model, what it must not do) hashed to the exact diff it authorizes *(Part II)*.
3. **Treat all code as untrusted, regardless of author.** No trusted-SI tier, no trusted-human bypass; identical mechanical gates for everyone *(Part III)*.
4. **Anchor truth to blockchains.** The intent chain, merge and release decisions, and audit-log hash chains are anchored to a public attestation registry (Ethereum/Base): a public, transparent, immutable, append-only record of who decided what, and when *(Part II 2.6, Parts IV, V, VI)*.
5. **Cross-audit with at least three models from three different labs and architectures; at least one auditor must be open weights/open source.** Audits are adversarial, not confirmatory; auditor independence is enforced mechanically *(Part IV)*.
6. **Migrate to post-quantum cryptography via hybrid deployment; the NSA advisory makes it directive-grade urgent.** Hybrid composition (classical + post-quantum, both must be broken) is the industry-standard migration path, the one Signal pioneered with PQXDH (X25519 + ML-KEM) and every major TLS deployment has followed. New Tier-1 builds ship hybrid on the finalized NIST standards (FIPS 203 ML-KEM, FIPS 204 ML-DSA, FIPS 205 SLH-DSA as backup); the classical side keeps covering today's attacks while the PQ side covers the quantum horizon. Legacy classical-only crypto runs only in transition mode with published sunset dates *(Part XI, 11.4)*.
7. **Run a standing 24/7/365 SI cyber defense operation.** Dedicated inference and agentic coding watch the estate around the clock, with defenders that are themselves monitored, audited, and scoped as tightly as any other agent *(Part XI)*.
8. **Design incentives that reward good actors.** Make honest behavior the most resource-efficient strategy: on-chain reputation, capped resources per agent, and spend/rate limits so misbehavior earns less than cooperation *(Part X)*.
9. **Fund security review capacity as a budget line.** Reviewer time and tooling must scale with generation volume; the review skip is the attacker's business model *(Part VIII)*.
10. **Keep SI power distributed and plural.** Many competing SI systems from many providers, none holding concentrated authority or pooled resources. Freedom is the distribution of power; despotism is its concentration *(Part X)*.

> The complete list of all 37 recommendations appears in the [Appendix](#appendix-full-list-of-recommendations) at the end of this document.

---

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

## Part I: The Threat Model, What Actually Changes

Classic software security assumes a human writes every line and a human reviewer could, in principle, understand every line. SI-generated code breaks both assumptions:

- **Volume defeats review.** An SI writes in minutes what a team writes in months. Human review becomes a bottleneck, and bottlenecks get waived under pressure.
- **Plausible-but-wrong is the new malicious.** The most dangerous defects in SI code are not obvious backdoors. They are subtly wrong error handling, off-by-one permission checks, mis-keyed crypto parameters, dependency pins that resolve to a typo-squatted package: code that looks clean, passes casual review, and fails exactly when an attacker needs it to.
- **The author is attackable.** The SI itself is an attack surface: its training data, its prompts and system prompt, its retrieved context, its tool responses, and its update channel can all carry injection. A compromised agent does not need to smuggle malware in code; it can simply be convinced to use its legitimate privileges badly.
- **Provenance is unverifiable by default.** "Who wrote this?" no longer has a meaningful answer.
- **Dependency poisoning at SI speed.** SI tools confidently reference packages that do not exist or that resolve to attacker-registered names ("slopsquatting"), and they can be steered toward vulnerable versions.

> **The design goal is therefore not "trust SI more carefully." It is: build systems where no single actor, human or SI, can introduce an undetectable, uncontained change.**

---

## Part II: Rooting Intent, Biometrically Anchored, Key-Controlled Human Authority

> **Foundation principle** *(added 1 December 2026 per David)*. Everything that follows (pipeline gates, supply chain, runtime, audits) depends on this: every machine-generated artifact ultimately traces to a biometrically anchored, key-controlled human decision. Where that anchor is absent, the system is unauditable by construction.

### 2.1 The Problem: Intent Is the Last Unforgeable Artifact, and It Is Currently Unauthenticated

Everything in later parts verifies what the code does. None of it verifies who decided it should exist and whether that decision was the human's own. In an untrusted-SI pipeline, the attack that outlasts every technical gate is simple: manufacture false intent. Forge the approval. Spoof the sign-off. Generate the "two human sign-offs." A system where approvals are electronic records is a system where approvals are synthetic, and SI makes them cheap to synthesize at scale.

The countermeasure is to root the origin of authority in something a human cannot delegate, forge, or have synthesized on their behalf: their biometric presence, bound cryptographically to a private key they alone control. Biometrics are the liveness and identity proof; keys are the authority and non-repudiation instrument. Neither is sufficient alone: biometrics alone are replayable and revocable-proof; keys alone are stealable and unattributable to a body. Together: a decision that provably came from a specific, live human holding a specific key.

### 2.2 The Architecture: Intent-Rooted Signing Chain

- **Biometric-bound key custody.** Every human in the authority chain holds a hardware-backed key (secure enclave / TEE / YubiKey-class) that is gated by biometric verification at the moment of use: fingerprint, face, or iris match required for the key to perform a signature. The key never leaves hardware; the biometric never leaves the device; the release is local and momentary. Possession of the device without the body produces nothing; coercion of the body without the device produces nothing.
- **Intent manifests, not just code signatures.** Before any Tier-1 change proceeds, the approving human signs an intent manifest: a structured, human-readable statement (what is being decided, why, which threat model it addresses, what it must not do), hashed together with the exact diff/spec it authorizes. The manifest is what the biometric-gated key signs. This binds the human to meaning, not merely to bytes: later behavioral verification (Part III) can be checked against the signed intent, and divergence between "what was approved" and "what was built" becomes a first-class alarm.
- **A chain of anchored authority.** Each stage records: author identity → intent manifest (biometric-key-signed) → gate results → auditor attestations → deploy decision (biometric-key-signed, separate key from the authoring authority). Every hop is a signed link; the chain is verifiable end-to-end without trusting any intermediate. Forgery at any hop invalidates the chain; there is no "just approve it" shortcut.
- **Public anchoring of the chain.** The hash of every signed link is anchored to a public blockchain (see 2.6). This makes the authority chain append-only and world-verifiable: no operator, insider, or attacker can silently rewrite, reorder, or delete a past approval. The blockchain is the tamper-evident public ledger; the signed links are the content it commits to.
- **Two-person biometric quorum for the highest stakes.** Tier-1 actions (release signing, key ceremony, emergency kill-switch, master-key rotation) require two independent humans, each biometric-verified and each holding distinct keys, signing within a bounded time window. A single compromised or coerced individual, or a single manipulated SI that fakes one approval, cannot clear the bar. *(This is the blockchain multisig insight, which David's Morpheus work already embodies, applied to the code-authority chain.)*

### 2.3 What Biometrics Can and Cannot Do, Stated Honestly

**Biometrics cannot:**

- Be revoked if compromised — a leaked fingerprint is leaked forever.
- Serve as secrets — they are identifiers, not passwords; never use biometric data as a key input directly.
- Operate remotely without careful liveness engineering — deepfakes make pure remote biometric verification weak, hence the hardware-gated local design above, which keeps the match and the key release in one physical device.
- Distinguish "the human approved" from "the human was deceived about what they approved."

**Therefore:** biometrics anchor identity and presence, keys anchor authority and non-repudiation, and the intent manifest anchors understanding: the human's comprehension of what they are approving is captured in their own structured words, hash-bound to the artifact. That closes the "deceived approver" gap partially and creates the evidentiary record to close it further over time.

**Privacy and data-minimization** *(per SOP-047 engineering standards)*: biometric templates never leave the secure hardware; systems store only attestation results ("live human X verified via device D at time T, key K signed manifest M"), never the biometric data itself. No biometric database exists to steal. This is the private-affiliations discipline applied to human bodies.

### 2.4 Implementation Path

- **Hardware issuance.** Authority keys generated on-device (never exported); enrollment binds key↔human under dual-observation ceremony; recovery requires the same quorum that rotation requires.
- **Gate integration.** Merge/deploy/revoke actions check for valid intent-manifest signatures from the required quorum, verify key attestation (hardware origin), and verify biometric-gate freshness (seconds old, not cached).
- **Flight-recorder extension.** The Part IV metadata gains two fields: intent-manifest hash and biometric-attestation reference. The manifest hashes are anchored to the public attestation registry (2.6). Incident forensics can now reconstruct which live human, with which key, approved what understanding from a record nobody can alter, closing the loop from artifact back to accountable intent.
- **Drill the failure modes.** Lost device (key revocation + re-enrollment quorum); coerced approval (time-delayed second approval for Tier-1, plus out-of-band confirmation channel); dead human (successor/quorum design: authority chains that deadlock when a key holder is unavailable are an availability vulnerability, not a security feature).

### 2.5 Why This Matters Specifically in the Untrusted-SI Era

SI can generate code, tests, audits, and approvals indistinguishable from a human's. It cannot (yet) generate a live biometric match on a hardware-bound key held by a specific human body. Rooting the intent chain in that anchor does not make the human right (humans approve wrong things), but it makes the accountability chain real: every decision traces to a body and a key, every approval is a deliberate physical act, and manufacturing fake intent stops being a software problem and becomes a physical-world problem. That is exactly the property the rest of this document builds toward: **the SI observes and proposes; the anchored human decides; the system makes the difference provable.**

### 2.6 Blockchain Anchoring: A Public, Transparent, Append-Only Record of Intent

Private audit logs have a fatal property in the untrusted-SI era: whoever controls the server controls the history. An attacker (or a manipulated agent with write access) can edit, reorder, or delete records, and no outsider can tell. The fix is to root the intent record in infrastructure whose history nobody can rewrite: a public blockchain.

- **Intent manifests as Verifiable Credentials, signers as DIDs.** Each biometric-gated intent signature is packaged as a W3C Verifiable Credential: issuer = the human's decentralized identifier (DID, bound to their hardware key), subject = the intent manifest hash and the artifact hash it authorizes, plus gate results and quorum evidence. Standard credential formats mean any auditor, regulator, or counterparty can verify the record with public tooling, no proprietary system required.
- **On-chain attestation registry.** The credential hashes are written to a public attestation registry on an established chain (an Ethereum Attestation Service-style contract on Ethereum or Base fits this stack natively). The chain provides three properties no private system can: **immutability** (records cannot
