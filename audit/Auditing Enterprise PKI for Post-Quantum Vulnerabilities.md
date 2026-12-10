# Auditing Enterprise PKI for Post-Quantum Vulnerabilities

Request definition · Dec 8, 2026 · @Petru

## Summary

This request asks for an audit that finds every place the enterprise PKI depends on quantum-vulnerable public-key cryptography (RSA, ECDSA, EdDSA, ECDH, DH), ranks those dependencies by risk, and judges how ready the PKI is to move to the NIST post-quantum standards.

The audit is a discovery and assessment exercise, not a migration. Its output is a cryptographic inventory, a risk-ranked findings register and a migration-readiness roadmap that leadership can fund and the PKI team can execute.

**Why now:** NIST has published the first post-quantum standards and set a deprecation date of 2030 and a disallowance date of 2035 for RSA and elliptic-curve algorithms. PKI hierarchies, long-lived roots and embedded device certificates take years to replace, so the inventory must start well ahead of those dates.

## Background: the quantum threat to PKI

A cryptographically relevant quantum computer (CRQC) running Shor's algorithm would break the math behind every public-key algorithm in today's PKI: RSA, finite-field Diffie-Hellman, and elliptic-curve schemes such as ECDSA, EdDSA and ECDH. Symmetric ciphers and hashes are only weakened (Grover's algorithm), so AES-256 and SHA-384 or larger remain adequate.

PKI is exposed in two distinct ways, and the audit must treat them separately:

- **Harvest now, decrypt later (confidentiality).** An adversary records encrypted traffic or data today and decrypts it once a CRQC exists. This hits key establishment: TLS and VPN handshakes, S/MIME encryption certificates, and any RSA or ECDH key transport. Data that must stay secret past the arrival of a CRQC is already at risk.
- **Trust now, forge later (authenticity).** Once a CRQC exists, an adversary can derive a CA's private key from its public key and mint valid-looking certificates, firmware or signed documents. This hits signatures: root and issuing CAs, code signing, document signing, device identity. It cannot be exploited before a CRQC exists, but long-lived roots, signed archives and field devices that cannot be updated must be fixed before then.

The usual way to frame urgency is Mosca's inequality: if the time data must stay secure plus the time needed to migrate is longer than the time until a CRQC, the organisation is already late. PKI migrations are slow because roots live 20 to 25 years, trust stores and devices must be updated before new chains are usable, and HSMs, protocols and relying-party software all need PQC support. Post-quantum signatures and keys are also much larger (an ML-DSA-65 signature is 3,309 bytes against 64 for ECDSA P-256), which affects certificate chains, constrained devices and protocol limits.

## Standards and regulatory baseline

The audit measures the PKI against NIST's final transition schedule: RSA, ECDSA, EdDSA, DH and ECDH are deprecated after 2030 and disallowed after 2035 ([NIST IR 8547, final, October 2026](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf)). Other frameworks below set earlier dates for specific sectors and use cases.

&#91;embedded content: PQC deadlines · NIST, CNSA 2.0, EU\]

CNSA 2.0 and the EU roadmap move the first deadlines to 2030, so high-risk and government-facing assets get five fewer years than the NIST default.

| Standard or guidance | What it sets | Status (as checked 8 Dec 2026) | Relevance to the PKI audit |
| --- | --- | --- | --- |
| [NIST IR 8547](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf) | Transition timeline; hybrid key establishment via SP 800-56C; dual or composite signatures accepted if one component is approved | Final, October 2026 | Primary deadline reference for every finding |
| FIPS 203 ML-KEM, FIPS 204 ML-DSA, FIPS 205 SLH-DSA ([NIST IR 8545](https://www.nist.gov/node/1877116)) | Approved PQC key encapsulation and signature algorithms | Final, August 2024 | Target algorithms for keys, certificates and signatures |
| FN-DSA (FIPS 206) and HQC ([NIST IR 8545](https://www.nist.gov/node/1877116)) | Compact lattice signature; backup code-based KEM | Under development per IR 8547 | Watch item; FN-DSA may suit constrained devices and chains |
| [RFC 9881](https://www.rfc-editor.org/info/rfc9881) | ML-DSA in X.509 certificates and CRLs | Published, October 2025 | Defines how PQC certificates are encoded; CA software must support it |
| [RFC 10073](https://datatracker.ietf.org/doc/draft-ietf-lamps-pq-composite-sigs/17/) | Composite ML-DSA plus RSA or ECDSA signatures | Published as Proposed Standard, 2026 | Option for hybrid hierarchies during transition |
| [NSA CNSA 2.0](https://postquantum.com/security-pqc/nsa-cnsa-2-0-faq-v2-1-update/) | Prefer PQC from 2025; exclusive for software and firmware signing and networking by 2030, browsers, servers, cloud and OS by 2033; new NSS acquisitions support CNSA 2.0 from 1 Jan 2027 | In force (US national security systems) | Applies if the enterprise serves US government or defence; a useful benchmark otherwise |
| [EU PQC roadmap](https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography) ([June 2025](https://cyber.gouv.fr/en/publications/jointly-led-international-publications/roadmap-for-the-transition-to-pqc/)) | Start transition by end of 2026; high-risk use cases on PQC no later than end of 2030 | Recommendation to Member States and critical infrastructure | Applies to EU operations, especially NIS2 entities |
| [CA/B Forum S/MIME ballot SMC013](https://cabforum.org/2025/07/02/ballot-smc-013/) | Allows ML-DSA and ML-KEM (non-hybrid) in publicly trusted S/MIME certificates | Adopted August 2025 | Public S/MIME can pilot PQC now |
| [CA/B Forum TLS ML-DSA ballot](https://cabforum.org/2026/05/21/2026-05-21-minutes-of-the-server-certificate-working-group/) | Would allow ML-DSA in publicly trusted TLS certificates | Under discussion; not adopted as of mid-2026 | Public TLS stays classical for now; Chrome 150 adds ML-DSA trust anchors for private PKI in TLS 1.3 |

NIST also advises deploying hybrid ML-KEM key exchange in TLS now, and federal agencies must enforce TLS 1.3 by 2 January 2030. The audit should confirm which of these frameworks are binding on the organisation (see open questions).

## Scope

The audit covers every certificate, key and trust decision that the enterprise issues, operates or relies on, whether from its own CAs or from public and vendor CAs.

| Area | In scope | Main quantum exposure |
| --- | --- | --- |
| CA hierarchy | Offline roots, policy and issuing CAs, cross-certificates, CA software and its PQC roadmap, CP/CPS documents | Forgery of any certificate in the hierarchy; roots live 20+ years |
| Key protection | HSMs (network, PCIe, cloud KMS), firmware levels, FIPS 140-3 validation status, PQC algorithm support, key ceremonies and backups | Hardware that cannot generate or store PQC keys blocks the whole migration |
| Revocation and status | CRLs, OCSP responders, CRL distribution points, timestamping authorities (TSA) | Forged revocation data and timestamps; larger PQC CRLs and responses |
| TLS | Public web, internal services, load balancers, API gateways, service mesh and mTLS, private PKI for TLS 1.3 | Harvest now, decrypt later on traffic; forged server identities |
| Code and firmware signing | Build pipelines, release signing keys, driver, container image and package signing, secure boot chains | Forged software updates; signatures that must verify for a device's whole life |
| Email and documents | S/MIME signing and encryption, document and PDF signing, long-term archives | Decryption of archived mail; forged signed records |
| Identity | User and device authentication certificates, smart cards and PIV, VPN and Wi-Fi (802.1X), SSH certificate authorities | Impersonation; harvest now, decrypt later on VPN sessions |
| IoT and OT devices | Manufacturer and device identity certificates, embedded trust anchors, field update mechanisms | Long-lived devices that cannot be re-keyed or updated in place |
| Certificate lifecycle tooling | CLM platforms, ACME, SCEP and EST endpoints, enrolment agents, discovery scanners | Tooling that cannot request, track or renew PQC certificates |
| Third parties | Public CAs, cloud provider PKI, SaaS and partner integrations that pin or validate enterprise certificates | Dependencies the enterprise cannot migrate on its own |

**Out of scope:** remediation and migration work itself, symmetric key management beyond key sizes in use, and general application security not tied to certificates or public-key cryptography. Penetration testing of CA infrastructure is out of scope unless added explicitly.

## Objectives

The audit succeeds when leadership can answer five questions with evidence: what we have, what is at risk, how soon, what blocks us, and what to do first.

1. **Build a complete cryptographic inventory** of certificates, keys, CAs and the algorithms, key sizes and validity periods in use, maintained as a cryptographic bill of materials (CBOM).
2. **Identify every quantum-vulnerable dependency**, separating confidentiality exposure (harvest now, decrypt later) from authenticity exposure (trust now, forge later).
3. **Rank exposures by risk**, using data and system lifetime, migration effort and the applicable regulatory deadline.
4. **Assess crypto-agility**: whether CA software, HSMs, CLM tools, protocols and relying parties can adopt ML-KEM, ML-DSA, SLH-DSA and hybrid or composite schemes, and how hard-coded algorithms are.
5. **Measure compliance gaps** against NIST IR 8547 and any binding frameworks (CNSA 2.0, EU roadmap, sector rules).
6. **Recommend a prioritised migration roadmap** with quick wins, vendor dependencies, decision points and indicative effort.

## Approach

The audit runs in five phases, with discovery and inventory taking the most effort. Indicative duration for a mid-sized enterprise is 10 to 14 weeks; the real figure depends on the answers to the open questions.

1. **Mobilise (weeks 1 to 2).** Confirm scope, binding frameworks and stakeholders. Collect CP/CPS documents, CA and HSM architecture diagrams, CLM exports and vendor contracts.
2. **Discover and inventory (weeks 2 to 7).** Combine several sources, because no single one is complete:
   - CA databases and CLM platforms for issued certificates.
   - Network scanning of TLS, VPN, SSH and mail endpoints.
   - Certificate Transparency logs for publicly issued certificates.
   - Host and code scanning for keystores, trust stores, pinned keys and hard-coded algorithms in source and binaries.
   - HSM and KMS key listings, and vendor attestations for appliances and IoT devices.
   - Record results in a CBOM (for example the CycloneDX CBOM format), one entry per asset with algorithm, key size, validity, owner, system and data classification.
3. **Assess risk (weeks 6 to 10).** Score each asset on:
   - Exposure type: confidentiality (harvest now, decrypt later) or authenticity (forge later).
   - Shelf life: how long the protected data or the signed artefact must stay trustworthy.
   - Replacement lead time: how long it takes to re-key, re-issue or replace the hardware.
   - Criticality and blast radius: a root CA ranks above a single server certificate.
   - Applicable deadline: 2030 or 2035 under NIST, earlier under CNSA 2.0 or the EU roadmap.
4. **Assess crypto-agility and readiness (weeks 6 to 10, in parallel).** Check PQC support and vendor roadmaps for CA software, HSMs, CLM, load balancers, browsers and OS trust stores, and devices. Test, in a lab, issuing ML-DSA and composite certificates and hybrid ML-KEM TLS handshakes. Measure the effect of larger keys and chains on constrained devices and protocols.
5. **Report and roadmap (weeks 10 to 14).** Consolidate findings, agree risk ratings with owners and present the roadmap to sponsors.

The audit is non-intrusive: scanning is read-only, no production keys are generated or exported, and offline CA or HSM work happens only within existing key ceremony procedures.

## Deliverables

| Deliverable | Contents | Audience |
| --- | --- | --- |
| Cryptographic inventory (CBOM) | Machine-readable record of every certificate, key, CA and algorithm in scope, with owners; reusable as the baseline for ongoing monitoring | PKI and security engineering |
| Findings and risk register | Each quantum-vulnerable dependency with its exposure type, risk score, deadline and owner | Risk, PKI owners, audit |
| Crypto-agility and vendor readiness assessment | PQC support status and roadmap for CA software, HSMs, CLM, network devices and IoT platforms, with lab test results | Architecture, procurement |
| Compliance gap analysis | Position against NIST IR 8547 and each binding framework, with the date each gap must close | Compliance, legal |
| Migration roadmap | Prioritised waves (for example: hybrid TLS key exchange and inventory automation first, then new PQC-capable roots and issuing CAs, then device and long-tail migration), dependencies, decision points and indicative effort | CISO, programme sponsors |
| Executive summary | Two-page view of exposure, top risks, deadlines and investment needed | Board and executive leadership |

## Roles, inputs and assumptions

**Roles.** An executive sponsor (typically the CISO) owns the outcome. A PKI owner provides access and validates findings. The audit team needs PKI, network, application security and OT or IoT expertise. System owners confirm data lifetimes and replacement constraints. Procurement handles vendor roadmap requests.

**Inputs needed from the organisation:**

- CP/CPS, CA and HSM architecture, and key ceremony records.
- Read access to CA databases, CLM platforms and HSM or KMS key listings.
- Approval and network access for read-only endpoint scanning.
- Asset inventory (CMDB) and data classification scheme.
- Contacts at key vendors (CA software, HSM, CLM, device manufacturers).

**Assumptions:**

- The organisation adopts NIST IR 8547 dates as the default baseline unless a stricter framework applies.
- No CRQC exists today; urgency comes from data lifetimes and migration lead times, not from an imminent break.
- The audit recommends but does not choose specific vendors or products.

## Open questions

- [ ] Which regulatory frameworks bind the organisation: CNSA 2.0 (US government or defence work), the EU roadmap and NIS2, or sector rules such as finance or healthcare?
- [ ] Is this an internal audit, an external third-party audit, or a readiness assessment to support a migration programme?
- [ ] How large is the PKI: number of CAs, approximate certificate count, sites and business units?
- [ ] Are IoT and OT devices in scope, and does the organisation manufacture devices or only operate them?
- [ ] Which data must remain confidential for more than 10 years (this drives harvest-now, decrypt-later priority)?
- [ ] Is an inventory or CLM tool already in place that the audit should build on?
- [ ] Should the audit include hands-on lab testing of PQC and hybrid certificates, or desk-based assessment only?
- [ ] What is the target date and budget, and who is the executive sponsor?

## Sources

Checked 8 December 2026.

- [NIST IR 8547, Transition to Post-Quantum Cryptography Standards (final, October 2026)](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf)
- [Quantum Computing Report on the final IR 8547](https://quantumcomputingreport.com/nist-releases-final-ir-8547-establishing-definitive-post-quantum-cryptography-transition-timeline-and-deprecation-schedules/)
- [NIST IR 8545, fourth-round PQC status report](https://www.nist.gov/node/1877116)
- [RFC 9881, ML-DSA in X.509](https://www.rfc-editor.org/info/rfc9881)
- [IETF composite ML-DSA signatures, published as RFC 10073](https://datatracker.ietf.org/doc/draft-ietf-lamps-pq-composite-sigs/17/)
- [NSA CNSA 2.0 FAQ update summary](https://postquantum.com/security-pqc/nsa-cnsa-2-0-faq-v2-1-update/)
- [European Commission, post-quantum cryptography policy](https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography)
- [Coordinated Implementation Roadmap for the Transition to PQC (ANSSI)](https://cyber.gouv.fr/en/publications/jointly-led-international-publications/roadmap-for-the-transition-to-pqc/)
- [CA/Browser Forum ballot SMC013](https://cabforum.org/2025/07/02/ballot-smc-013/)
- [CA/Browser Forum Server Certificate WG minutes, 21 May 2026](https://cabforum.org/2026/05/21/2026-05-21-minutes-of-the-server-certificate-working-group/)
