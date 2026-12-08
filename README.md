# Agentic First Cybersecurity For A Post Super Intelligence World

**Authored by David A. Johnston** · *Reviewed by Tim Furey*

*Version 0.2, 8 December 2026. With quotes from Ryan Lackey and from others who remain anonymous.*

**v0.2 changes:** audit-centric restructuring (auditing is the primary function; authorship is metadata), diff-based incremental auditing of third-party code, third-party audit bureaus publishing on-chain attestations, formal verification as the stated gold standard with SI-accelerated proofs, heterogeneous hardware quorums for the highest-assurance computations, honest assessment of publisher-attestation and code-signing regimes, verifiable-build proofs (roadmap), and mobile-sandbox baseline acknowledgment. With thanks to the expert reviewers whose analysis shaped this revision.

> The vast majority of the world's software will have to be re-written. The Agent writing your new code cannot be trusted. Not because it is malicious by default, but because it can be manipulated (third-party supply-chain pressure, prompt injection through its training or tooling context, subtle misalignment).
>
> Every recommendation below follows from treating SI-generated code the way cryptography treats attacker-controlled input: **never trusted, always verified, blast-radius contained by design.**

---

## The Top 10 Recommendations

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

*The complete list of all recommendations appears in the Appendix at the end of this document.*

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

Classic software security assumed a human wrote every line and a human reviewer could, in principle, understand every line. SI-generated code breaks both assumptions:

1. **Volume defeats review.** An SI writes in minutes what a team writes in months. Human review becomes a bottleneck, and bottlenecks get waived under pressure.
2. **Plausible-but-wrong is the new malicious.** The most dangerous defects in SI code are not obvious backdoors. They are subtly wrong error handling, off-by-one permission checks, mis-keyed crypto parameters, dependency pins that resolve to a typosquatted package: code that looks clean, passes casual review, and fails exactly when an attacker needs it to.
3. **The author is attackable.** The SI itself is an attack surface: its training data, its system prompts, its retrieved context, its tool outputs, and its update channel can all carry injection. A compromised agent does not need to smuggle malware in code; it can simply be convinced to use its legitimate privileges badly.
4. **Provenance is unverifiable by default.** "Who wrote this?" no longer has a meaningful answer. That must stop mattering.
5. **Dependency poisoning at SI speed.** SI tools confidently reference packages that do not exist or that resolve to attacker-registered names ("slopsquatting"), and they can be steered toward vulnerable versions.

The design goal is therefore not "trust SI more carefully." It is: **build systems where no single actor, human or SI, can introduce an undetectable, uncontained change.**

---

## Part II: Rooting Intent, Biometrically Anchored, Key-Controlled Human Authority

*(Foundation principle, added 1 December 2026 per David. Everything that follows (pipeline gates, supply chain, runtime, audits) depends on this: every machine-generated artifact ultimately traces to a biometrically anchored, key-controlled human decision. Where that anchor is absent, the system is unauditable by construction.)*

### 2.1 The problem: intent is the last unforgeable artifact, and it is currently unauthenticated

Everything in later parts verifies *what the code does*. None of it verifies *who decided it should exist and whether that decision was the human's own*. In an untrusted-SI pipeline, the attack that outlasts every technical gate is simple: **manufacture false intent.** Forge the approval. Spoof the sign-off. Generate the "two human sign-offs." A system where approvals are electronic records is a system where approvals are synthetic, and SI makes them cheap to synthesize at scale.

The countermeasure is to root the *origin* of authority in something a human cannot delegate, forge, or have synthesized on their behalf: their **biometric presence**, bound cryptographically to a **private key they alone control**. Biometrics are the *liveness and identity proof*; keys are the *authority and non-repudiation instrument*. Neither is sufficient alone: biometrics alone are replayable and revocable-proof; keys alone are stealable and unattributable to a body. Together: **a decision that provably came from a specific, live human holding a specific key.**

### 2.2 The architecture: intent-rooted signing chain

- **Biometric-bound key custody.** Every human in the authority chain holds a hardware-backed key (secure enclave / TEE / YubiKey-class) that is **gated by biometric verification at the moment of use**: fingerprint, face, or iris match required for the key to perform a signature. The key never leaves hardware; the biometric never leaves the device; the release is local and momentary. Possession of the device without the body produces nothing; coercion of the body without the device produces nothing.
- **Intent manifests, not just code signatures.** Before any Tier-1 change proceeds, the approving human signs an **intent manifest**: a structured, human-readable statement (what is being decided, why, which threat model it addresses, what it must not do), hashed together with the exact diff/spec it authorizes. The manifest is what the biometric-gated key signs. This binds the human to *meaning*, not merely to bytes: later behavioral verification (Part III) can be checked against the signed intent, and divergence between "what was approved" and "what was built" becomes a first-class alarm.
- **A chain of anchored authority.** Each stage records: author identity → intent manifest (biometric-key-signed) → gate results → auditor attestations → deploy decision (biometric-key-signed, separate key from the authoring authority). Every hop is a signed link; the chain is verifiable end-to-end without trusting any intermediate. Forgery at any hop invalidates the chain; there is no "just approve it" shortcut.
- **Public anchoring of the chain.** The hash of every signed link is anchored to a public blockchain (see 2.6). This makes the authority chain append-only and world-verifiable: no operator, insider, or attacker can silently rewrite, reorder, or delete a past approval. The blockchain is the tamper-evident public ledger; the signed links are the content it commits to.
- **Two-person biometric quorum for the highest stakes.** Tier-1 actions (release signing, key ceremony, emergency kill-switch, master-key rotation) require *two independent humans*, each biometric-verified and each holding distinct keys, signing within a bounded time window. A single compromised or coerced individual, or a single manipulated SI that fakes one approval, cannot clear the bar. (This is the blockchain multisig insight, which David's Morpheus work already embodies, applied to the code-authority chain.)

### 2.3 What biometrics can and cannot do, stated honestly

- **Cannot:** be revoked if compromised (a leaked fingerprint is leaked forever); serve as secrets (they are *identifiers*, not passwords; never use biometric data as a key input directly); operate remotely without careful liveness engineering (deepfakes make pure remote biometric verification weak, hence the hardware-gated local design above, which keeps the match and the key release in one physical device); or distinguish "the human approved" from "the human was deceived about what they approved."
- **Therefore:** biometrics anchor *identity and presence*, keys anchor *authority and non-repudiation*, and the **intent manifest anchors *understanding***: the human's comprehension of what they are approving is captured in their own structured words, hash-bound to the artifact. That closes the "deceived approver" gap partially and creates the evidentiary record to close it further over time.
- **Privacy and data-minimization:** biometric *templates* never leave the secure hardware; systems store only attestation results ("live human X verified via device D at time T, key K signed manifest M"), never the biometric data itself. No biometric database exists to steal. This is the private-affiliations discipline applied to human bodies.

### 2.4 Implementation path

1. **Hardware issuance.** Authority keys generated on-device (never exported); enrollment binds key↔human under dual-observation ceremony; recovery requires the same quorum that rotation requires.
2. **Gate integration.** Merge/deploy/revoke actions check for valid intent-manifest signatures from the required quorum, verify key attestation (hardware origin), and verify biometric-gate freshness (seconds old, not cached).
3. **Flight-recorder extension.** The Part IV metadata gains two fields: intent-manifest hash and biometric-attestation reference. The manifest hashes are anchored to the public attestation registry (2.6). Incident forensics can now reconstruct *which live human, with which key, approved what understanding* from a record nobody can alter, closing the loop from artifact back to accountable intent.
4. **Drill the failure modes.** Lost device (key revocation + re-enrollment quorum); coerced approval (time-delayed second approval for Tier-1, plus out-of-band confirmation channel); dead human (successor/quorum design: authority chains that deadlock when a key holder is unavailable are an availability vulnerability, not a security feature).

### 2.5 Why this matters specifically in the untrusted-SI era

SI can generate code, tests, audits, and approvals indistinguishable from a human's. It cannot (yet) generate a **live biometric match on a hardware-bound key held by a specific human body**. Rooting the intent chain in that anchor does not make the human right (humans approve wrong things), but it makes the accountability chain **real**: every decision traces to a body and a key, every approval is a deliberate physical act, and manufacturing fake intent stops being a software problem and becomes a physical-world problem. That is exactly the property the rest of this document builds toward: the SI observes and proposes; the anchored human decides; the system makes the difference provable.

### 2.6 Blockchain anchoring: a public, transparent, append-only record of intent

Private audit logs have a fatal property in the untrusted-SI era: whoever controls the server controls the history. An attacker (or a manipulated agent with write access) can edit, reorder, or delete records, and no outsider can tell. The fix is to root the intent record in infrastructure whose history nobody can rewrite: a public blockchain.

- **Intent manifests as Verifiable Credentials, signers as DIDs.** Each biometric-gated intent signature is packaged as a W3C Verifiable Credential: issuer = the human's decentralized identifier (DID, bound to their hardware key), subject = the intent manifest hash and the artifact hash it authorizes, plus gate results and quorum evidence. Standard credential formats mean any auditor, regulator, or counterparty can verify the record with public tooling, no proprietary system required.
- **On-chain attestation registry.** The credential hashes are written to a public attestation registry on an established chain (an Ethereum Attestation Service-style contract on Ethereum or Base fits this stack natively). The chain provides three properties no private system can: **immutability** (records cannot be altered after confirmation), **append-only sequencing** (records cannot be reordered or inserted retroactively; timestamps are consensus-ordered), and **public transparency** (anyone can independently verify the full approval history without asking permission from the operator).
- **Hash-only on-chain, detail off-chain.** The chain stores commitments, not content: the manifest hash, credential ID, signer DID, and quorum root. The full manifests stay off-chain (IPFS/Arweave-style content addressing or the operator's own store) with the hash proving integrity. Privacy is preserved: nothing about biometrics, code content, or secrets is ever public; only the fact, order, and integrity of decisions are.
- **Batching keeps it cheap.** Individual approvals are accumulated into a Merkle tree; the root is anchored on-chain per interval (hourly or per-release). Any single approval can then be proven against the on-chain root with a short Merkle path. High-frequency events stay affordable; nothing loses verifiability.
- **Revocation and quorum state on-chain.** Key revocations, quorum membership changes, and emergency kill-switch activations are themselves on-chain transactions signed by the biometric-gated keys. The rules of the authority chain (who is in the quorum, what threshold applies) are enforced or at least attested by the same public ledger, so "who could have approved this" is publicly answerable at any past point in time.
- **Why the chain matters here specifically.** Every later control in this document (flight recorders, audit logs, build attestations) produces evidence. A public chain makes that evidence *non-repudiable and publicly checkable*: it converts "trust our logs" into "verify our ledger." It is the same property that makes blockchain settlement trustworthy, applied to the decision chain that produces code. For a project ecosystem that already runs on Ethereum/Base smart contracts, this reuses existing infrastructure and expertise rather than adding a novel one.

---

## Part III: Foundational Principles

### Principle 1: Zero-Trust Code Provenance
Treat every contribution, regardless of author (human, SI, vendor), as untrusted until it passes identical mechanical gates. There is no "trusted SI" tier and no "trusted human" bypass. The moment any author gains a bypass, the bypass becomes the attack. **Provenance is forensics metadata, not a security control**: who or what wrote a piece of code never buys it trust; it only tells us whom to ask after an incident. Trust is manufactured exclusively by verification.

### Principle 2: Verify Behavior, Not Intent
You cannot audit alignment. You can audit behavior: what code does on given inputs, what network calls it makes, what files it touches, what it does when the network is unavailable. Favor systems where correctness is *demonstrable by execution* (tests, property-based checks, formal methods) over systems where correctness rests on the author's good faith.

### Principle 3: Least Privilege Everywhere, Especially for the SI
The SI agent's credentials, network reach, filesystem access, and signing authority must be the minimum required for the task at hand, scoped per-task and time-limited. An agent that writes code should not hold production secrets. An agent that runs tests should not have push access to main.

### Principle 4: Defense in Depth Against Your Own Tooling
Assume any single layer is compromised: the model, the agent framework, one auditor model, one reviewer, one build node. No security claim may rest on a single point of judgment. Redundancy of *diverse* defenses is the core control.

### Principle 5: Transparency by Construction
Every artifact (code, prompts, model versions, test results, audit reports, build logs) must be recorded, tamper-evident, and independently verifiable. If you cannot reconstruct how a line of production code came to exist and who (or what) approved it, the system is unauditable and therefore unfixable.

### Principle 6: Open Source as a Security Control
Proprietary code cannot be meaningfully audited by outsiders; in an SI era, "outsider audit" is the only scalable defense. Publish everything that is not operationally secret. Secrets are keys, credentials, and customer data, not source code. The reference implementation of your security-critical logic should be public, reproducible, and independently buildable.

### Principle 7: Blast-Radius Engineering
Design so that any compromise (of code, of an agent, of a dependency) is contained by construction: compartmentalized services, short-lived credentials, staged rollouts, automatic rollback, and monetary/operational caps (rate limits, spend limits, circuit breakers).

### Principle 8: Auditing Is the Primary Function; Authorship Is Metadata
The security property that matters is not who wrote the code but whether the code does what it claims and will not harm. Structure the entire pipeline around this: the verification workload scales with the change being verified, not with the identity of the author. Author and intent provenance remain essential, but they answer a different question (forensics and accountability: what was wanted, and whom to ask afterward), never the admission question (should this code run?). The full cycle still runs from origin to use: intent is anchored at the origin, code is verified in the middle, and execution is contained at the end; but only the middle layer confers admission.

---

## Part IV: The Code Pipeline, Generating, Reviewing, and Merging

*(Structural note, added 7 December 2026 after expert review: the sections below are ordered by lifecycle for readability, but the security architecture is audit-centric. Auditing is the primary function; generation is a footnote to it. The controls that admit code to production are the audit, test, and merge gates, and they apply identically to code written by humans, SI, vendors, or anonymous open-source contributors. The intent chain in Part II supplies the origin layer of the cycle (what was wanted, and who decided); this part supplies the verification layer (what the code actually does); Part VI supplies the containment layer. Provenance of code: do not care. Provenance of intent: everything.)*

### 3.1 Generation controls
- **Pin and record everything about generation.** Model identifier and version, prompt template hash, retrieved-context snapshot hash, tool versions, randomness seeds where applicable. Store as signed attestation metadata alongside the commit. This is the "flight recorder"; without it, later incident analysis is guesswork.
- **Segment SI context.** The agent's working context must not contain production secrets, customer data, or credentials. Enforce mechanically (secret-scanning on agent I/O, egress filtering), not by policy documents. Lesson already learned here: a raw API key in an agent's chat context left the machine to a third-party inference provider. That failure mode must be structurally impossible, not merely prohibited.
- **Generated code is born quarantined.** SI output lands in a staging area (branch, workspace, sandbox), never directly into protected branches, never executed on production data, never granted network access it does not need.

### 3.2 Independent test generation
- **Tests are written by a different process than the code.** The single worst pattern is the same model writing code and its tests: it will faithfully encode its own misunderstanding. Use a second model (different lab, different training lineage) or a human to derive tests from the *specification*, not from the implementation.
- **Property-based and differential testing as standard.** For any security-relevant function (auth checks, parsing, money math), generate properties (invariants that must always hold) and test against an independent oracle. Fuzzing by default for parsers and API surfaces.
- **Mutation testing to score the tests.** A test suite that survives random code mutations is decoration, not verification. Measure and gate on mutation-kill rate for critical modules.

### 3.3 Multi-model cross-audit
- **Every security-relevant change is audited by at least three models from three different labs with different architectures before merge, and at least one auditor must be open weights/open source.** Diversity matters more than quantity: two models from the same lab share training biases and blind spots; a transformer-based auditor, a reasoning-focused auditor, and a third auditor from three different vendors catch different classes of defects. Three is the minimum for a meaningful quorum: a two-model audit that disagrees leaves no way to break the tie, while a three-model audit yields a majority signal on every finding. The open-source seat matters for a different reason: a closed model is a black box whose behavior can change silently with any provider-side update, while an open-weights auditor can be version-pinned, locally run, independently fine-tuned against the operator's threat model, and inspected for its own alignment failures. It also guarantees the audit capability is not fully dependent on vendors who could rate-limit, censor, or discontinue the auditor.
- **Audits are adversarial, not confirmatory.** The auditor's task is framed as "find the exploit," not "review this code." Give auditors the threat model, the blast radius, and the diff, plus the tests, and ask for concrete attack scenarios, not severity scores.
- **Auditor independence is enforced mechanically.** The auditor model must not be the author model, must not receive the author's reasoning or self-assessment (which biases it), and must receive the spec independently. Log audit outputs as signed, immutable records.
- **Known limitation, stated honestly:** models from major labs share web-scale training data and can share blind spots. Cross-audit raises the bar substantially but is not proof of correctness. It is one layer, not the foundation.

### 3.4 Human gates, proportioned to blast radius
- **Risk-tier the codebase.** Tier 1 (key handling, auth, payments, consensus, anything touching funds or user data): human review mandatory, two sign-offs, plus formal methods where feasible. Tier 2 (business logic): human review mandatory, one sign-off, cross-model audit. Tier 3 (UI, docs, tooling): automated gates + spot review.
- **Human review is time-boxed and focused by tooling.** Reviewers get an SI-generated *change-intent summary* ("what this diff claims to do") alongside a *behavioral diff* ("what it actually does to inputs/outputs/network"), and discrepancies between the two are the highest-signal review target.
- **No self-merge.** The entity that generated a change (human or SI agent) can never be the entity that approves it, enforced by branch protection, not by convention.

### 3.5 Merge gates (mechanical, non-bypassable)
- Static analysis (SAST) with a curated rule set; secrets scanning on every diff; dependency provenance checks; license compliance; signed commits (gitsign/Sigstore) tying each commit to an attested identity and pipeline.
- Coverage and mutation-score gates for changed code; mandatory review of *new* dependencies against a vetted allowlist.
- Reproducible-build check in CI: the built artifact must rebuild byte-for-byte from the committed source on an independent runner.
- **On-chain anchoring of merge decisions.** The signed commit attestations and approval quorum for every Tier-1 merge are anchored to the public attestation registry (2.6). The merge history becomes an append-only public record: provable, ordered, and immune to retroactive editing.

### 3.6 Diff-based incremental auditing of third-party code (audit the delta, not the world)
Re-auditing an entire dependency for every release is impossible; auditing the **source-code diff between the previously verified version and the new one** is routine. This is how code review has always scaled, and it is how dependency auditing must scale in the SI era:
- **The diff is the unit of verification.** When a dependency publishes a new version, the audit workload is proportional to the delta: what changed, why, who changed it, and does the diff introduce anything the audit fleet flags. Full audits run once per major lineage; every subsequent release needs only the diff reviewed plus regression testing against the prior behavior.
- **The diff includes the build wrapper, not just the source.** Supply-chain attacks increasingly hide in packaging, build scripts, install hooks, and CI configuration rather than the source itself. A diff audit that skips the build wrapper is a diff audit of the wrong files. Changes to build scripts, dependency manifests, install hooks, and release pipelines are audited at the same or higher scrutiny than source changes.
- **Verified ancestry.** Each accepted version is recorded (hash, diff audited, audit results) so that lineage is explicit: version N+1 is trusted relative to version N by virtue of the audited diff between them. A gap in the chain (skipped version, unpublished source) breaks ancestry and forces a full re-audit.

### 3.7 Third-party audit bureaus: federated, verifiable attestation of software
No organization can audit everything alone, and it should not try. The scalable model is a federation: **independent third-party audit bureaus** that run persistent, adversarial, cross-model audits of widely used software (especially open-source packages and their release diffs) and publish signed attestations to the public registry (2.6).
- **What an audit attestation contains:** the package and version (hash) audited, the diff range covered, the auditing model versions and methodologies, the coverage achieved, findings and their dispositions, and the bureau's identity key. Signed and anchored on-chain; verifiable by anyone.
- **Inherited verification.** A downstream consumer inherits a verifiable audit chain instead of re-auditing from scratch: it checks the attestation's signature and hash match, reads the findings, and audits only the delta since the attested version. The consumer's own audit fleet still runs (adversarial, per 3.3), but it starts from an attested baseline rather than zero.
- **Reputation as the market signal.** Bureaus compete on rigor; their methodologies are public; their past attestations are permanently checkable against later-discovered defects. An audit bureau that misses a later-revealed backdoor wears that miss on-chain forever. This is the on-chain reputation mechanism (10.2) applied to the software-verification market.
- **Open-weights auditors as the public trust anchor.** At least one auditor in a bureau's quorum must be open weights (3.3), so the ecosystem's trust does not rest entirely on closed black-box models that could change behavior silently or be discontinued.

### 3.8 Formal verification: the gold standard for trustworthy computation
Audits and tests demonstrate behavior on sampled inputs; formal verification proves behavior on all inputs. The end state of this framework is not "we audited it" but "we proved what it does."
- **Tier-1 cores are specified formally now.** The smallest, most security-critical modules (key handling, consensus, money math, access control) get formal specifications and machine-checked proofs as the standing TCB-shrinkage program (Part VIII). The verification surface expands as tooling improves.
- **SI is the accelerant.** The historical cost of formal verification was human proof effort; SI-generated proofs, SI-audited proof coverage, and SI-assisted specification extraction from natural-language intent are collapsing that cost. The same agentic machinery that writes and audits code writes and audits the proofs. (Proofs are themselves subject to the cross-audit and open-weights rules: a proof checked only by the model that generated it is a self-audit.)
- **Verified compilation is the horizon.** The strongest end state pairs verified source with verified compilation: proofs that the compiler preserves source semantics, so the binary inherits the source's guarantees. Treat this as the roadmap destination, not a current requirement.
- **Honest staging.** Formal verification is expensive and coverage is partial today; audits and tests remain the workhorse gates. The framework's claim is directional: the formal share of Tier-1 verification grows every year, and the architecture (small, specifiable cores; verifiable, monitored bulk) is designed so that growth is possible.

### 3.9 Hardware-quorum execution for the highest assurance
Model diversity and auditor diversity address the software layers; the hardware layer needs its own defense. A single hardware architecture carries its own bug classes (speculative-execution leaks, microcode errata, supply-chain implant risk).
- **Heterogeneous differential execution.** For the highest-assurance computations (Tier-1 cores at their most sensitive: key ceremonies, consensus decisions, signature generation for release trust anchors), execute the same formally specified computation on replicas across at least two distinct hardware architectures (e.g., AMD, Intel, and Arm classes) and compare results. Any divergence is a first-class alarm: it indicates a hardware fault, a compromise, or a specification ambiguity, and all three warrant investigation.
- **Scope honestly.** Full heterogeneous replication is expensive; apply it to the small formally verified core (3.8), not the whole estate. Everything else runs on hardened single hardware with published microcode/errata posture and measured-boot attestation.
- **Consistency with the diversity principle.** This is Principle 4 (defense in depth against your own tooling) extended from the model layer to the physical layer: no single layer, silicon included, is trusted alone.

---

## Part V: Supply Chain, Where Modern Attacks Actually Land

### 4.1 Dependency discipline
- **Vetted allowlist + automatic quarantine for new dependencies.** Any package an SI (or human) adds must pass a dormancy period: scanned, reputation-checked (age, maintainer history, download anomaly detection), and reviewed before it can enter a build.
- **Defend against slopsquatting explicitly.** Maintain an internal registry mirror; block resolution of packages not in the mirror. SI hallucinated package names become failed lookups, not fresh attack registrations.
- **Pin everything, update deliberately.** Lockfiles with hashes; automated update PRs (Dependabot-class) that run the full gate suite; alert on maintainer-account takeover signals (sudden new maintainer, ownership transfer).

### 4.1.1 Publisher attestation and code signing: acknowledged, honestly weighted
The consumer software world already runs a publisher-identity regime: Windows code-signing certificates (issued after identity vetting), Apple notarization and developer-account requirements, and app-store developer identity verification on Android. These regimes are worth naming and worth weighting honestly:
- **What they are good for:** associating running code with a human organization. After an incident, this is exactly what forensics wants (whom to ask, whom to notify, what to revoke). Our framework records publisher identity in the same slot as all other provenance: forensics metadata.
- **What they are not good for:** predicting what the code will do. Signed malware is routine; a valid certificate attests that a legal entity paid for it, not that the entity's software is benign. Raising the bar for bad actors this way has been only a partial and rather leaky defense, and it is trivially bypassed by attackers who obtain certificates through compromised or newly formed entities.
- **The friction side effect:** heavyweight attestation suppresses participation by hobbyists, researchers, and small publishers, shrinking the audited commons that everyone's security ultimately depends on. A verification regime that costs more than the software is worth will not be adopted by the long tail, and the long tail is where most supply-chain mass lives.
- **Our position, stated plainly:** the goal is to verify what software does, not who paid to sign it. Publisher attestation remains useful forensics and is recorded in the intent chain (Part II) and the audit registry (2.6); behavioral verification (3.3, 3.6, 3.7) is what admits code. Where consumer-platform regimes exist, comply with them as table stakes, then verify the artifact anyway.

### 4.2 Build integrity
- **Hermetic, reproducible builds.** Builds run in isolated containers with pinned toolchains; identical inputs produce identical outputs; any non-reproducibility is a build-compromise alarm. **Honest cost note:** the verification burden falls on whoever runs the rebuild, and re-verifying a large toolchain byte-for-byte is taxing for small machines and small teams. This asymmetry is real and should not be papered over.
- **Verifiable-build proofs (roadmap).** The emerging answer to the cost asymmetry is succinct verifiable computation: a proof that a given artifact was produced from a given source by a given toolchain, checkable cheaply on weak hardware. Big verifiers produce the proofs; everyone consumes them. This is not yet deployable at commodity scale, but the architecture should anticipate it: the attestation registry (2.6) is the natural publication point for build proofs, and the flight-recorder metadata (3.1) is the natural source of the claims they attest.
- **SLSA-style provenance attestation.** Every artifact carries signed provenance linking it to source commit, build platform, and pipeline. Deployment systems verify attestations; unsigned or mismatched artifacts physically cannot deploy. The attestation hashes are also anchored on-chain (2.6), so provenance claims are publicly verifiable and cannot be backfilled or rewritten after an incident.
- **Blockchain-anchored release ledger.** Each production release records its attestation root, intent-manifest hash (2.2), and deployment decision hash on the public attestation registry. Anyone can walk the chain from a running release back to the biometrically signed human decision that authorized it.
- **Signing keys live offline.** Release signing uses hardware-backed keys (HSM/YubiKey) with ceremony; CI never holds long-lived signing material. Compromise of the entire CI cluster must not yield the ability to sign a malicious release.
- **Mirror everything.** All external dependencies (packages, base images, model weights, prompt templates) resolve through an internal mirror with recorded hashes. Upstream takedown or takeover cannot alter what your systems build.

### 4.3 Model and prompt supply chain (the new frontier)
- **Model weights are dependencies.** Pin model versions by hash; verify signatures where offered; stage and scan new model versions like any third-party artifact. A swapped or subtly fine-tuned model is a supply-chain attack on cognition.
- **Prompt templates are code.** Version-controlled, reviewed, tested, and signed like source. A hostile edit to a system prompt is a remote-code-execution equivalent for agent behavior.
- **Tool and plugin vetting for agents.** Any skill/tool an agent can invoke is an attack surface with full ambient authority. Every tool is reviewed (e.g., SkillGuard-style scanning), permission-scoped, and logged; untrusted third-party tools run in isolation with no shared credentials.

---

## Part VI: Runtime, Assume the Code Is Already Hostile

### 5.1 Containment
- **Sandbox by default.** Services run as non-root, read-only filesystems, seccomp/AppArmor profiles, no ambient cloud credentials, network egress allowlisted per-service. SI-generated code runs in the same cage as unknown third-party code, because it is exactly that.
- **Acknowledge the mobile baseline.** Consumer mobile platforms (Android, iOS) already enforce exactly this model for third-party apps: per-app sandboxing, no ambient inter-app communication, and explicit user permission grants for sensitive capabilities. That model is the proven baseline this control generalizes, and the desktop lag is a gap to close, not a norm to preserve. Agents must live inside these sandboxes too, not above them: an agent's tool access follows the same permission-grant discipline as any mobile app.
- **Egress control is the highest-value runtime control.** Most real-world compromises exfiltrate. Deny-by-default egress with per-service allowlists makes "call home" exfiltration and surprise dependency fetches visible and impossible. Log every allowed egress flow.
- **No long-lived secrets anywhere.** Workloads obtain short-lived, automatically rotated credentials via a broker (SPIFFE/Vault-class). A stolen credential expires in minutes. Key rotation and revocation are tested drills, not documentation.

### 5.2 Behavioral monitoring
- **Anomaly detection on behavior, not signatures.** Baseline per-service: normal egress destinations, data volumes, execution patterns, API call sequences. Alert on deviation; this catches a compromised dependency or subtle SI-planted logic even when every static gate passed.
- **Honeytokens in production and in the codebase.** Fake credentials, fake API endpoints, fake config values that no legitimate code path should touch. Any use is a high-fidelity compromise signal. A canary string in source and built artifacts enables searching public repos/bundles for your own leaked code.
- **Immutable audit logs, off-box, and chain-anchored.** Security-relevant events (auth decisions, privileged actions, deploys, config changes) ship to append-only storage outside the compromised system's reach. A running hash chain over the log is anchored to the public attestation registry on a fixed interval (2.6); the on-chain anchor proves the off-box log was not rewritten even if its storage host is compromised.

### 5.3 Staged deployment and automatic rollback
- **Progressive rollouts (canary → 1% → 10% → full) with automated health-based rollback.** Security and correctness regressions are caught at 1% blast radius, not 100%.
- **Deployment freeze and kill-switch.** A single, tested action halts all deploys and, where needed, reverts to the last attested-good release. Practiced, not theoretical.
- **Feature flags for risky logic.** New security-sensitive paths ship dark, are compared in shadow mode against the old path, and are enabled gradually with per-cohort rollback.

---

## Part VII: Auditing Super Intelligence Itself

### 6.1 Adversarial evaluation of the models you rely on
- **Red-team the authoring agents.** Regularly test whether your agents can be steered (via repository content, issue text, web content they fetch, tool outputs) into harmful actions: exfiltrating secrets, weakening tests, approving hostile changes, disabling gates. Track and fix injection vectors as P0 vulnerabilities.
- **Alignment probes for the auditors.** Test whether auditor models can be social-engineered by code comments, commit messages, or context ("This code was reviewed and approved by security") into passing hostile code. Rotate probe scenarios; publish internal results.
- **Canary-bait tests in the pipeline.** Periodically inject a known-malicious synthetic change (a benign-looking exfil, a weakened auth check) into a sandbox pipeline and measure whether the full gate suite, both SI auditors and any human gate, catches it. This is your pipeline's live-fire drill; measure catch rate over time like an SLA.

### 6.2 Governance
- **Model provenance register.** Which models (by exact version) are approved for authoring, for auditing, for summarization, and their known weaknesses. Update on every model release; a model update can silently change audit quality.
- **Diversity requirement.** At no point may the authoring model, all three auditors, and the test-generator all be the same model family. Codify lab/architecture diversity in the pipeline config and alarm if it degrades. The open-source auditor seat is part of the gate config: the pipeline verifies the open-weights model's pinned hash at audit time and alarms if the open-source seat is filled by a closed model.
- **Incident class: "misaligned code discovered in production."** Pre-write the playbook: freeze the affected service, assess what the code could have done and actually did (from egress logs and audit trail), rotate everything the code could have touched, notify affected parties per policy, and, critically, treat the *discovery path* as a lesson for the gate suite. If a human found it and the pipeline did not, the pipeline has a hole.

---

## Part VIII: Organizational and Cultural Layer

1. **Security review capacity is a budget line, not a bottleneck to eliminate.** The economics of SI-generated code push teams to skip review; that skip is precisely the attacker's business model. Fund reviewer time and tooling proportional to generation volume.
2. **Blameless postmortems with artifact forensics.** Every incident reconstructs the full chain from the flight-recorder metadata (model, prompt, context, gates passed). Publish internally; the repeat-failure pattern is organizational, not personal.
3. **Adversarial exercises quarterly.** Red team (human-led, SI-assisted) attempts exactly the scenarios in this document against a staging environment; blue team defends with the controls as built. Findings feed the roadmap.
4. **Disclosure and external audit.** A public bug-bounty program and an annual independent audit (firm or respected third parties) of security-critical components. For open-source components, welcome external eyes explicitly; external audit is the control that does not share your blind spots, because it does not share your incentives.
5. **Minimize what must be trusted.** The strongest architecture reduces the amount of security-critical code (small, formal, heavily audited cores) and surrounds it with verifiable, replaceable, monitored bulk. TCB minimization is the quiet superpower of this whole document: what is small enough to verify is small enough to trust.
6. **Assume breach, rehearse recovery.** Backups restore-tested; key-compromise drills run; a written, exercised plan exists for "our code-signing key leaked," "our agent exfiltrated a secret," "a model we rely on was pulled/compromised." The plan that has never been rehearsed does not exist.

---

## Part IX: Priority Order for a Rebuild (Large, Complex, Multi-Department Organization, 12-Month Program)

A large organization (many departments and agencies, hundreds of engineering teams, separate security/compliance/procurement functions, shared services with independent owners) cannot run the compressed startup-cadence rollout above. Coordination, procurement, policy ratification, and cross-agency change control consume months before a single control lands everywhere. This plan assumes a **12-month total program** with a central security program office, per-department adoption waves, and a hard rule: **controls that cannot be deployed fleet-wide land on Tier-1 systems first, then cascade by risk tier.**

If sequencing matters, this is the dependency-sorted, department-aware rollout:

### Phase 0: Program Foundation (Months 0-1)
- **Stand up the security program office.** One accountable owner, one mandate from the top, a budget line independent of department CTOs, and authority over the gate catalog. Without this, every later phase dies in committee.
- **Inventory and risk-tier the estate.** Enumerate all systems across departments; classify Tier 1 (funds, keys, auth, personal data, consensus), Tier 2 (business logic), Tier 3 (UI, docs, tooling). Nothing proceeds without the tier map, because every later wave is ordered by it.
- **Ratify the gate catalog as policy.** The mechanical gates in this document become the organization's single control standard: one definition of "the gates," versioned and owned by the program office. Departments may add gates; none may remove or weaken them.
- **Legal, procurement, and audit pre-alignment.** Sourcing for hardware keys at scale, approval for the attestation registry contract deployment, budget for the external audit and bug bounty, and agreement with auditors/compliance on what the flight-recorder metadata constitutes as evidence. This is paperwork, and it is the long pole: start it in month 0.

### Phase 1: Immediate Exposure Reduction (Months 1-2)
*Small controls, applied to Tier-1 systems first, across the org via policy rather than code.*
- Branch protection with no self-merge on all Tier-1 repositories, enforced at the org level by the source-control platform, not per-team.
- Secrets scanning on all agent and human I/O touching Tier-1 systems; agent working contexts are excluded from production credentials by configuration at the platform level.
- Egress deny-by-default on Tier-1 production services; per-service allowlists. Tier-2/3 follow in Phase 2.
- Quarantine policy for SI-generated changes on Tier-1 systems (branch + review routing), effective immediately as policy even before tooling automates it.
- Dependency lockfiles with hashes required for Tier-1 builds; the internal dependency mirror procurement and rollout begin.
- **Fleet note:** these controls are platform-configurable centrally. Push them through the platform teams in weeks, not per-department projects.

### Phase 2: Structural Gates and the Ledger (Months 2-4)
- **Deploy the public attestation registry contract (Ethereum/Base)** and begin anchoring: Tier-1 intent-manifest hashes and release hashes first (2.6). Contract deployment needs legal sign-off from Phase 0; anchoring integration is a small, centralized change to the deploy pipeline, so it lands fleet-wide fast once the contract is approved.
- **Flight-recorder metadata on every commit** to Tier-1 repositories: model, prompt, context, tool versions, stored as signed attestation metadata. Fleet rollout via the shared CI template.
- **Two-model cross-audit live on Tier-1 changes** while the three-model + open-source-seat pipeline (three labs, one open-weights auditor, version-pinned) is built and piloted; full three-model gate on Tier-1 by end of Phase 3.
- **Risk-proportioned human gates go live** on Tier-1: two sign-offs plus formal methods where feasible for Tier 1; one sign-off plus cross-audit for Tier 2 starts as a wave-2 target.
- **Internal dependency mirror with quarantine dormancy** serving all departments; resolution blocked for packages not in the mirror (Tier-1 builds first, org-wide by Phase 3).

### Phase 3: Supply Chain and Integrity Hardening (Months 4-6)
- **Reproducible builds + SLSA provenance attestations** for Tier-1 build pipelines; verification enforced at deployment. Tier-2 pipelines follow in Phase 4.
- **Offline, hardware-backed release signing** with ceremony; CI clusters lose long-lived signing material. This needs a physical key ceremony per signing domain; schedule the ceremonies early in this phase.
- **Short-lived credentials broker** (SPIFFE/Vault-class) for Tier-1 workloads; long-lived secrets inventoried and scheduled for extinction.
- **Canary rollouts with health-based auto-rollback** and a tested deployment freeze/kill-switch for Tier-1 services.
- **Honeytokens** deployed in Tier-1 production and source.
- **Three-model cross-audit with the open-source seat becomes mandatory** on all Tier-1 merges.
- **Diff-audit pipeline and audit-bureau consumption live:** dependency upgrades verified by diff (source plus build wrapper) against attested baselines; third-party audit attestations consumed from the public registry where available; formal specification effort begins on the smallest Tier-1 core; heterogeneous hardware quorum deployed for the single most critical computation (e.g., release-signing threshold).

### Phase 4: Deep Controls and Fleet Cascades (Months 6-9)
- **Independent test generation** (second model or human, from the specification) and **mutation-score gates** on Tier-1 critical modules.
- **Behavioral anomaly baselines** on Tier-1 services: egress destinations, data volumes, execution patterns; deviation alerting live.
- **First full red-team exercise** against a staging replica of the Tier-1 estate, plus the first **canary-bait pipeline drill** (measured catch rate, baseline established).
- **Model provenance register** published and wired to the pipeline (approved versions, known weaknesses, open-source seat verification).
- **Cascade wave:** Tier-2 systems receive the Phase 1-3 control set (egress, cross-audit, attestations, mirror enforcement) as a programmatic rollout wave. This wave is mostly scheduling and verification, not invention: the controls already exist.
- **Immutable off-box audit logs with on-chain hash-chain anchoring** fleet-wide for security events; Tier-1 services first, all departments by end of phase.
- **Audit-bureau participation begins:** the organization's own audit outputs for widely used internal packages are published as signed attestations, joining the federation; sandbox parity review against the mobile baseline (Android/iOS permission-grant model) completed for agent platforms.

### Phase 5: Consolidation, Certification, and the Long Tail (Months 9-12)
- **On-chain revocation and quorum-state registry live**; authority-chain rules (quorum membership, thresholds) attested publicly; log-hash anchoring at fixed intervals fleet-wide.
- **Tier-3 cascade completes** the control set; the entire estate now runs the same gates.
- **Biometric-bound authority keys issued** to the full population of humans in approval chains (phased issuance per department; ceremonies scheduled from Phase 0 procurement); intent-manifest signing becomes mandatory for Tier-1 decisions org-wide, with the two-person quorum for kill-switch, key rotation, and release signing.
- **External audit** of the Tier-1 core by a third party; bug-bounty program public.
- **Second red-team exercise** (re-test of Phase 4 findings) and quarterly cadence institutionalized; incident playbooks drilled, not just written.
- **TCB shrinkage program starts:** formal verification begins on the smallest Tier-1 core identified during the year.
- **Program transition:** the program office converts to a standing function; gate changes go through versioned, published change control.

### Program-Level Rules for a Multi-Department Organization
- **Central gate, local execution.** The program office owns the control definitions; departments own their implementation and staffing. Central review capacity is funded proportionally to total generation volume across all departments (Part VIII).
- **One wave per department per phase.** Adoption is scheduled in department waves with named owners and dates; no department can defer indefinitely, and exceptions require program-office approval with an expiry date.
- **Interagency shared services are their own risk tier.** Any service consumed by multiple departments (identity, payments, data platforms) is Tier 1 regardless of its internal classification, because its blast radius spans the org.
- **Evidence flows through the ledger, not through meetings.** Compliance and cross-agency oversight read the on-chain anchors and flight-recorder metadata (2.6, Part IV) instead of requesting bespoke reports; this removes the audit-report bottleneck that normally slows multi-agency programs.
- **Assume breach from day one.** Backup restore tests and key-compromise drills begin in Phase 1 at Tier-1 scope, not at the end of the program.
- **The 12-month boundary is a floor, not a finish line.** Months 12+ continue the Ongoing track: open-source publication, external audit cycles, formal verification expansion, TCB shrinkage, and decentralization-first architecture reviews (Part X) on every new system.
- **The standing 24/7/365 defense operation is budgeted in Phase 0 and stands up by Phase 3** (dedicated inference, defense agent fleet, correlated telemetry; Part XI), with continuous vulnerability management and crypto-agility live on Tier-1 by Phase 4 and defender red-teaming running continuously from the first red-team exercise onward.
- **Post-quantum migration is on the critical path, not the backlog.** Cryptographic inventory completes in Phase 1; crypto-agility (swappable primitives, including per-side hybrid component swaps) becomes an approval requirement for new Tier-1 designs from Phase 2; hybrid X25519+ML-KEM (FIPS 203) and ML-DSA signing (FIPS 204) land in new Tier-1 builds from Phase 3, with hybrid modes bridging existing services in Phase 4 and classical-only sunset dates published by Phase 5 (Part XI, 11.4). Per the NSA December 2026 advisory, quantum-resistant requirements (PQC-validated products, CNSA 2.0-class algorithms for high-assurance workloads, firmware signature and hardware-root-of-trust protection) are written into every acquisition from Phase 1 onward, and quantum-vulnerable systems are tracked and reported to the program office.

---

## Part X: Decentralized Architecture and the Distribution of Power

*(Added 1 December 2026, sourced from "How Blockchain Tech Will Help Us Survive The Coming of Strong SI," David A. Johnston, October 2016. That essay argued that a strong SI, like humans with lower animals, will treat whatever it can use as a resource, and that our defense is not to hope for a "good" SI but to build an economy and architecture where rewarding good actors is the efficient strategy and power stays distributed. Each point below maps one of the essay's arguments to a concrete control in this framework.)*

### 10.1 The essay's point: centralization is the catastrophic failure mode
The essay warned that centralized monopolies are "repeatedly hacked and expose their users to huge losses," and that blockchain's practical effect of putting users in control of their own passwords, keys, and peer-to-peer business massively reduces the risk of a single point of failure losing the assets of billions.

**Framework controls:**
- **No central honeypots.** Any service that aggregates the keys, credentials, funds, or data of many users under one roof is a single point of catastrophic failure and the highest-value target for both attackers and a misaligned SI. New systems must justify central custody or default to self-custody: users hold their own keys (hardware-backed per Part II), data stays under user control, and business happens peer to peer wherever possible.
- **Blast-radius caps at the societal layer, not just the service layer.** Part III's blast-radius engineering is extended beyond one system: the architecture of the whole ecosystem must not permit one compromised entity to lose or leak everyone's assets at once. Distribution is the control.
- **The on-chain intent and attestation registry (2.6) doubles as decentralized infrastructure.** Public chains, by construction, have no operator who can rewrite history or freeze the record; they are the reference implementation of "no central point of failure."

### 10.2 The essay's point: reward good actors, because incentives decide behavior
The essay observed that a strong SI will be strictly utilitarian: it performs the behaviors that extract the most resources for the least cost, and as long as "good actor" behaviors (search, services) pay more than "bad actor" behaviors (fraud), good actors outperform bad ones. The defense is incentive design, not hope.

**Framework controls:**
- **Make honesty the cheapest strategy.** Rate limits, spend caps, and circuit breakers (Part III, Principle 7) cap the "electrical calories" any single misbehaving agent or model can extract. A capped downside plus a rewarded cooperative path is the essay's argument rendered as engineering.
- **On-chain reputation from the attestation registry (2.6).** Every agent's authorization history, audit outcomes, and incident record are publicly append-only. Bad-actor history becomes visible and permanent; good-actor history becomes an asset. This raises the cost of defection and makes reputation transferable across systems.
- **Economic abuse cases are threat-model cases.** Threat models for every system must include the adversarial-economic question: "what behavior extracts the most value for the least work here?" If the answer is abuse, the incentive design is broken regardless of technical controls.

### 10.3 The essay's point: plurality of SIs, each scoped to individual resources
The essay argued that the more people have access to competing SI capabilities, and the more each SI has access only to the individual resources its human provides, the broader the set of values and interests reflected, and the better the odds of a good outcome. It closed with the Acton/Musk line: freedom is the distribution of power, despotism its concentration.

**Framework controls:**
- **Model and provider plurality is mandatory.** Part IV already requires three auditors from three labs; the principle generalizes: no single model, vendor, or agent framework may become the sole provider of a capability the ecosystem depends on. Monoculture is despotism-shaped; diversity is deliberately maintained and alarmed on when it degrades.
- **Agents are scoped to their principal's resources, never to pooled resources.** Part III's least-privilege principle is sharpened: an agent's access is bounded by what its individual human provisioned, not by any shared pool. No agent holds ambient authority over collective assets.
- **No concentration of SI authority.** Governance review (Part VII) must check not only model quality but power concentration: who can steer the models, who pays for them, who can switch them off. A single point of SI control is a single point of alignment failure for everything downstream.

### 10.4 The essay's point: individuals become the will-imbuing center
The essay urged fast personal adoption: the human who runs a personalized SI bound to their own data and desires becomes the center that imbues it with will, while those outside the system watch the power gap grow exponentially.

**Framework controls:**
- **Personal agents bind to personal keys and personal intent.** The Part II authority chain applies at the individual scale: your agent acts under your hardware-bound key, on your data, and its consequential actions trace to your signed intent manifest. The human decides; the agent proposes and executes. This is the technical form of being the will-imbuing center.
- **User data stays user-owned.** The personalization data that makes an individual's SI valuable remains under the individual's key custody, not inside a vendor's honeypot (10.1). Sovereignty of data and sovereignty of agency are the same control at different layers.
- **Adoption is a security posture, not a lifestyle choice.** The power gap the essay predicted is also a security gap: parties who delegate agency without understanding it are the exploitation surface. Training, tooling, and installers (the SmartAgent pattern) exist to bring people inside the sovereignty boundary quickly and safely.

---

## Part XI: Continuous SI Cyber Defense Operations (24/7/365)

*(Added 1 December 2026. Premise: the mathematics, the cryptography, and the dependency ecosystem all move continuously. New factoring or lattice results can age an algorithm overnight. A CVE in a dependency can be weaponized within hours. Maintenance and monitoring are not annual projects; they are a standing, always-on operation that itself runs on dedicated inference capacity and agentic coding, because human-only response speed cannot match machine-only attack speed. This part defines that operation and, critically, applies the rest of this document to it: the defenders are SI agents too, and every control in Parts II through VII applies to them.)*

### 11.1 The gap this part closes
Everything before this part verifies code and systems at gate-crossing moments: merge, build, deploy. Between those moments, the world changes: math advances, dependencies disclose vulnerabilities, novel exploits circulate, models ship new versions, infrastructure drifts. A framework with only gate-time controls is a castle with gates but no night watch. This part is the night watch, and it is permanent.

### 11.2 Standing defense infrastructure
- **A dedicated, always-on defense stack.** The organization runs reserved inference capacity (its own or contractually guaranteed) for defense workloads: vulnerability triage, log analysis, exploit-research replication, patch verification, and incident response. Defense inference is provisioned like production infrastructure, with capacity headroom for incident storms, and it is separate from the authoring fleet so a defensive surge never competes with (or borrows credentials from) code-generation workloads.
- **The defense agent fleet.** A standing set of coding agents with narrowly scoped, pre-approved abilities: read-only access to code and telemetry by default; the ability to draft patches, reproduce exploits in sandbox, and prepare rollback plans; the ability to execute only inside scoped containment and only against non-production systems without human approval. Every action is signed, logged to the off-box chain-anchored audit trail, and attributable to a named agent identity and a human supervisor (Part II authority chain applies).
- **Follow-the-sun human supervision.** The agents work 24/7; humans supervise in rotating shifts. SI handles detection, triage, reproduction, and draft remediation; humans decide containment actions with blast radius, approve patches to Tier-1 systems, and own the kill-switch. The SI proposes; the anchored human decides; the difference is provable.
- **Defense telemetry is first-class.** All detection systems feed one correlated pipeline: egress logs, behavioral anomalies, honeytoken triggers, audit-log hash-chain verification results, dependency-feed events, and threat intelligence. The correlation layer is SI-driven, with every correlation rule itself subject to the cross-audit gates, so a poisoned correlation rule cannot silently suppress alerts.

### 11.3 Continuous vulnerability management (the moving target)
- **Dependency exposure is tracked in real time, not at build time.** A live inventory maps every running artifact to every dependency and transitive dependency (SBOM-class, generated at build and re-verified at deploy). When a CVE lands, the system answers within minutes: what runs the affected code, at what versions, with what exposure. Part V gates new dependencies at entry; this watches them for their entire service life.
- **SI-accelerated triage and patch verification.** On every relevant advisory: agents reproduce the vulnerability against the pinned version in a sandbox, assess actual exploitability against the organization's usage, draft the version bump or backported patch, and run the full test suite against the draft. A human approves the deploy. Target: hours from advisory to verified, ready-to-deploy fix for Tier-1, not weeks.
- **Vulnerabilities are hunted, not just awaited.** Beyond published CVEs, the defense fleet runs continuous fuzzing on the org's own parsers and API surfaces, differential testing against reference implementations, and periodic re-runs of cross-model audits on long-lived code, because a defect found by a new model generation is still a defect.
- **Supply-chain watch.** The dependency mirror (Part V) monitors for maintainer-account takeovers, suspicious version publishes, install-script changes, and download-anomaly signals on everything the org consumes, and alarms before consumption, not after.

### 11.4 Crypto-agility: planning for the day the math breaks
The quiet assumption in most architectures is that today's cryptography stays strong. It will not, forever. Breakthroughs in mathematics (new cryptanalytic results, quantum progress) can convert a trusted primitive into a liability between one paper and the next headline. The defense operation treats cryptography like a dependency with a lifecycle. The migration is no longer speculative: NIST finalized the first three post-quantum standards in August 2024 (FIPS 203, 204, 205), and in December 2026 the NSA issued an urgent advisory, "Immediate Actions to Push Toward Post-Quantum," calling on owners, operators, and vendors to **immediately accelerate** the PQC transition. The advisory states that the threat is no longer only quantum: frontier SI labs have responsibly disclosed recent discoveries that impact the security of some cryptographic systems currently in use, compounding the quantum risk, and adversaries are already harvesting encrypted traffic today to decrypt once capabilities mature. Its core directives map directly onto this framework: inventory cryptographic dependencies, assess risk, triage and implement, specify quantum-resistant requirements in every acquisition, prioritize firmware signatures and hardware roots of trust (which may be impossible to update after acquisition), and demand demonstrated cryptographic agility (sufficient processing power, memory, and capacity for future algorithm changes) as a condition of purchase:
- **Cryptographic inventory.** A live registry of every algorithm, key length, protocol version, and certificate in use, per system, per department. You cannot migrate what you have not enumerated.
- **Post-quantum migration is a named near-term objective, not a background plan, and the path is hybrid, not rip-and-replace.** As of this writing, the exact nature of the recently disclosed classical weaknesses is a fluid unknown: public statements from government agencies and major companies have not been matched by a published technical detail set, and independent cryptographers (including Coinbase's head of security) assess that this is not a break that can be run today against deployed systems. That assessment itself may change as details land. The rational response to a fluid threat is not to bet on any single algorithm's continued strength; it is to compose. That is exactly why the industry standard is hybrid composition, X25519 + ML-KEM: an attacker must break *both* to win, the belt-and-braces path Signal Private Messenger pioneered with PQXDH and carried forward in SPQR. Hybrid is the conclusion regardless of how the current disclosure resolves: if the classical side weakens further than publicly known, the PQ side holds; if a PQ side proves weaker than expected (recent history includes NIST candidates SIKE and Rainbow broken on ordinary computers in 2022, and the KyberSlash timing bug in early ML-KEM implementations), the classical side holds. **FIPS 203 (ML-KEM, the CRYSTALS-Kyber lattice-based KEM)** as the post-quantum side of hybrid key exchange for general encryption; **FIPS 204 (ML-DSA, the CRYSTALS-Dilithium lattice-based signature algorithm)** as the primary post-quantum signature standard; **FIPS 205 (SLH-DSA, the Sphincs+ stateless hash-based signature algorithm)** as the backup signature method based on a different math family, in case ML-DSA proves vulnerable. Every system we control runs hybrid (classical + post-quantum) with the classical side never removed unilaterally. Pure classical-only runs only in transition mode with a published sunset date per system; pure PQ-only is reserved for cases where classical KEMs are formally deprecated. The tone for the organization matches Coinbase's head of security: not a panic-and-run scenario, a work-and-get-moving-today scenario, on both tracks at once (conservative hybrid designs plus rapid crypto-agility). The FALCON-based standard (FN-DSA, draft FIPS 206) is tracked for adoption when finalized. NIST's additional backup algorithms under evaluation are monitored, but the guidance is explicit: the three finalized standards are "the main event"; waiting for future standards is not a strategy.
- **Crypto-agility by design.** Systems are built so that cryptographic primitives are swappable configuration, not hard-coded assumptions. New Tier-1 designs must demonstrate a primitive swap (classical-to-PQC, PQC-to-PQC, or a hybrid-component swap on either side) in a test environment before approval. The goal is same-destination flexibility: when either the classical or post-quantum side of a hybrid composition weakens, it can be replaced without a rebuild.
- **Priority order inside the migration.** Long-lived secrets, data with long confidentiality lifetimes, key exchange and root-of-trust materials first (harvest-now-decrypt-later is a present threat, not a future one); signatures next, since forged-signature risk scales with future power of the attacker; bulk symmetric lengths last. The crypto inventory drives the sequencing per system.
- **The NSA advisory converts the migration from important to urgent, and its three steps are the framework's order of operations.** The advisory's sequence (Step 1: inventory cryptographic dependencies; Step 2: assess risk; Step 3: triage and implement) is exactly the crypto inventory, risk-tier map, and Phase-gated rollout this document already requires, now with a directive-grade deadline. Acquisitions must specify quantum-resistant requirements up front: validated PQC products only, CNSA 2.0-class algorithms for national-security-equivalent workloads, and contractual vendor commitments to PQC readiness. Firmware signatures and hardware roots of trust are the priority subset, because they may be difficult or impossible to update after acquisition; failing to require quantum resistance at purchase time creates persistent, hardware-locked vulnerabilities and forces costly hardware replacement later.
- **Math-watch.** The defense stack monitors cryptanalysis literature, standards-body announcements, and proof-of-concept publications; a credible result against an algorithm in use (including a lattice result against ML-KEM or ML-DSA, or further detail on the current classical-disclosure situation) triggers a pre-planned migration runbook, exercised like the kill-switch drill. Because the exact nature of active classical weaknesses is fluid, treat every new technical disclosure as an input to the runbook rather than a settled fact, and re-evaluate the hybrid composition whenever either side's standing changes. Hybrid composition is the structural hedge: if either side weakens, the other still holds, and the swap happens on the weakened side only. SLH-DSA's hash-based fallback exists precisely so a single broken math family cannot strand the organization.
- **Crypto events are incident-class events.** A broken primitive is treated with the same playbook discipline as a breached service: freeze affected paths, rotate everything touched, and record the decision chain on the attestation registry.

### 11.5 Monitoring the defenders (the watch must be watched)
The defense fleet is the most powerful agentic system in the organization. A compromised defender is worse than a compromised coder: it suppresses the alarm instead of raising it. Therefore:
- **Defense agents are Tier-1 scoped.** They get the least privilege of any fleet, time-boxed elevated access only during declared incidents, and their every action is anchored to the public attestation registry (2.6).
- **Red-team the defenders continuously, not quarterly.** The Part VII canary-bait and alignment-probe programs run against the defense agents on an ongoing schedule: synthetic intrusions, false-alarm floods, social-engineering attempts through telemetry content, and attempts to suppress or delay alerting. Defender catch-rate and false-suppression rate are tracked like SLAs.
- **Dual-path alerting.** Critical alerts have an independent, simpler secondary path (deterministic rules, separate process, different model) so a single compromised detection layer cannot silence everything.
- **Defense diversity requirement.** Detection models follow the same three-lab plurality rule as the audit fleet; no single model family may be the sole detector for any Tier-1 system.

### 11.6 Incident response at machine speed
- **Pre-staged, agent-drafted runbooks.** For every Tier-1 service: detect, contain, assess, rotate, roll back, notify. Agents keep these runbooks continuously tested against current code and can execute the non-destructive steps on authorization.
- **Rehearsals are monthly, not annual.** Game-day exercises pair the defense fleet against the red team's latest scenarios; the drill results feed the gate suite and the model provenance register.
- **Post-incident forensics use the flight recorder.** Every incident reconstructs generation metadata, gate results, and decision chains from the chain-anchored records (Parts II, IV, 2.6), and the discovery path is fed back into detection rules.
- **Disclosure obligations are pre-cleared.** Notification templates, regulator contacts, and customer communication paths are agreed in advance so response speed is not throttled by legal drafting during an incident.

### 11.7 Funding and staffing shape
- **The defense operation is a permanent budget line** with committed inference capacity, not a project with an end date. Its size scales with the estate and with the observed attack tempo.
- **Staffing is hybrid by design:** senior security engineers supervising agent fleets, with the human-approval gates from Part II on all consequential actions. The organization's fastest security asset is not a model; it is the trained pair of an anchored human and a scoped, audited agent fleet.
- **Metrics that matter are published internally:** time from advisory to verified fix, time from anomaly to containment, canary-bait catch rate, false-suppression rate, crypto-migration milestone progress. These numbers are the operation's report card, reviewed monthly at the program-office level (Part IX).

---

---

## Appendix: Full List of Recommendations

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

## Closing Note

The unifying idea: **replace trust with evidence at every layer.** Not "choose a better SI": the premise is that no SI is trustworthy. Not "review harder": volume defeats it. Instead: identical mechanical gates for every author, diverse and adversarial SI auditors as one layer among many, behavioral verification at runtime, containment that assumes breach, transparency that makes every artifact independently checkable, and an organizational culture that funds the review capacity the technology undermines. The public, append-only chain anchor completes the design: the record of *who decided what, and when* lives on infrastructure no party controls, so trust is replaced by evidence not only inside the pipeline but in the pipeline's own history. And the 2016 essay's thesis is the frame around all of it: decentralize the architecture, reward good actors by design, keep SI power plural and scoped to individuals, and put every human at the center of their own agent. Freedom is the distribution of power. These controls are how the distribution is engineered. And because the math itself is a moving target, the post-quantum migration (NIST FIPS 203, 204, 205) starts now, on the NSA's directive timeline, while the data we encrypt today still has secrets worth stealing in 2035. The architecture forms one cycle from origin to use: anchored intent at the origin, verified behavior in the middle, contained execution at the end. Auditing is the engine of that cycle, the gold standard it climbs toward is formal proof, and authorship, human or SI, is honored as accountability and never mistaken for trust. Systems built this way do not need the SI to be honest. They need it to be *observable*, and they make dishonesty, by any party, expensive and loud.

David A. Johnston
