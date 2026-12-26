# Security Assessment — Work Sample

**Sodik Tursunboev** · Application Security & Security Research · Warsaw, Poland
[sodik.eu](https://sodik.eu) · [linkedin.com/in/sodik-tursunboev](https://linkedin.com/in/sodik-tursunboev) · hello@sodik.eu

A redacted sample of an authorized application security assessment. The client, the product, and all exploitation detail are withheld under a confidentiality agreement — everything here is safe to share publicly.

## What it was

An authorized security assessment of a **university student-management platform** — a chat bot, a web app, an admin panel, a mobile client, and its SQL datastore, handling student personal data. Full source-code review plus dynamic testing in an isolated environment, synthetic data only. Each developer fix was independently re-tested across multiple remediation cycles.

## Results

| Severity | Found |
|---|---|
| High | 10 |
| Medium | 35 |
| Low | 36 |
| Policy / Informational | 1 |
| **Total** | **82** |

- **All 10 high-severity findings fixed and verified.**
- **0 open findings at close.**
- A final class-by-class adversarial ("red-team") pass found no new exploitable issue.
- Severity rated with CVSS 4.0; every reported finding manually reproduced before inclusion.

## Representative findings

Described at a generic, class level only — no client-identifying or exploitation detail.

- **Broken access control — High.** Privileged actions trusted a client-supplied identifier without a server-side ownership check. Fix: centralized server-side authorization on every sensitive endpoint. *Remediated — verified.*
- **Identity-verification bypass — High.** An identity attribute was validated against a value the same request could influence. Fix: verify against an independent trusted source and require staff review. *Partially remediated.*
- **Unsafe file processing — High.** File type was inferred from client-supplied data, letting a crafted file reach an unintended processor. Fix: strict format allow-list enforced at decode time, plus resource caps. *Remediated — verified.*
- **Server-side request forgery — Medium.** The server fetched an input-influenced URL without restricting the destination. Fix: destination host allow-list, fixed scheme/port, no redirects. *Remediated — verified.*

## Documents

- **[Project summary (one page)](Project-Summary.pdf)**
- **[Assessment case study](Security-Assessment-Case-Study.pdf)**
- **[Sample technical finding](Sample-Technical-Finding.pdf)**

A client-signed completion attestation and a reference from the application owner are available to prospective employers on request.

---

*Redacted work sample. Client, product, and technical exploitation detail are withheld under a confidentiality agreement. This repository contains no vulnerability or exploitation detail.*
