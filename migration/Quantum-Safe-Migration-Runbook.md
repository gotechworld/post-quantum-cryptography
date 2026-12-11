# Quantum-Safe Migration Runbook

## Objective
Produce decision-ready evidence for replacing quantum-vulnerable public-key cryptography without disrupting interoperability.

## 1. Define scope
- Business unit/system:
- Data types and confidentiality lifetime:
- Internet-facing, partner-facing, internal, or offline:
- Required availability and rollback window:
- Owner and technical contact:

## 2. Discover cryptography
Record each use of RSA, finite-field Diffie–Hellman, elliptic-curve Diffie–Hellman, ECDSA, or other public-key mechanisms in code, certificates, APIs, devices, CI/CD, backups, and vendor services.

| Asset | Protocol/component | Current algorithm | Data lifetime | Exposure | Owner | Evidence link |
|---|---|---|---|---|---|---|
| | | | | | | |

## 3. Select a target
- Key establishment or encryption: evaluate **ML-KEM** and any approved hybrid profile.
- Digital signature: evaluate **ML-DSA**; evaluate **SLH-DSA** where a hash-based alternative is required.
- Symmetric controls: retain appropriately sized, approved symmetric algorithms; PQC does not replace symmetric cryptography.
- QKD: consider only with a documented physical-link, authentication, equipment, relay, and operational risk case.

## 4. Test sequence
1. Baseline current handshake, certificate chain, payload size, latency, CPU, memory, and failure rate.
2. Add the target algorithm in a non-production environment.
3. Test positive paths: key establishment, decryption, signing, and verification.
4. Test negative paths: altered ciphertext, altered signature, wrong key, unsupported parameter, expired certificate, and oversized message.
5. Test interoperability across every client, server, proxy, HSM, and library boundary.
6. Run load, latency, MTU, certificate-chain, and logging tests.
7. Record rollback command, configuration, and owner.

## 5. Acceptance gate
- [ ] Correct standardized algorithm and parameter set documented.
- [ ] Security provider/library version pinned and reviewed.
- [ ] Positive and negative tests pass.
- [ ] No unacceptable handshake, certificate, MTU, or latency regression.
- [ ] Monitoring and alerting identify algorithm fallback.
- [ ] Rollback tested in the same environment.
- [ ] Risk owner approves the pilot.

## 6. Evidence record
**Decision:**
**Target algorithm:**
**Why this target:**
**Known limitations:**
**Test date and build:**
**Pass/fail evidence:**
**Rollback trigger:**
**Approver:**

> Rule: never mark an asset quantum-safe because a vendor uses the word “quantum.” Mark it safe only when the algorithm, boundary, test evidence, and operational owner are known.


