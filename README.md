# Security Assessment Portfolio

**Sodik Tursunboev** · Application Security & Security Research · Warsaw, Poland
[sodik.eu](https://sodik.eu) · [linkedin.com/in/sodik-tursunboev](https://linkedin.com/in/sodik-tursunboev) · hello@sodik.eu

Redacted samples from freelance security assessments I've carried out for app owners, under authorization. Clients, products, and all exploitation detail are withheld under confidentiality agreements — everything here is safe to share publicly.

---

## Engagement 1 — University student-management platform

An authorized security assessment of a **university student-management platform** — a chat bot, a web app, an admin panel, a mobile client, and its SQL datastore, handling student personal data. Full source-code review plus dynamic testing in an isolated environment, synthetic data only. Each developer fix was independently re-tested across multiple remediation cycles.

### Results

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

### Representative findings

Described at a generic, class level only — no client-identifying or exploitation detail.

- **Broken access control — High.** Privileged actions trusted a client-supplied identifier without a server-side ownership check. Fix: centralized server-side authorization on every sensitive endpoint. *Remediated — verified.*
- **Identity-verification bypass — High.** An identity attribute was validated against a value the same request could influence. Fix: verify against an independent trusted source and require staff review. *Remediated — verified.*
- **Unsafe file processing — High.** File type was inferred from client-supplied data, letting a crafted file reach an unintended processor. Fix: strict format allow-list enforced at decode time, plus resource caps. *Remediated — verified.*
- **Server-side request forgery — Medium.** The server fetched an input-influenced URL without restricting the destination. Fix: destination host allow-list, fixed scheme/port, no redirects. *Remediated — verified.*

### Documents

- **[Project summary (one page)](Project-Summary.pdf)**
- **[Assessment case study](Security-Assessment-Case-Study.pdf)**
- **[Sample technical finding](Sample-Technical-Finding.pdf)**

A client-signed completion attestation and a reference from the application owner are available to prospective employers on request.

---

## Engagement 2 — React Native + Supabase mobile app

A full-scope penetration test of a **production Expo/React Native + Supabase mobile app**, live on Google Play and the App Store, under signed authorization. Source review, release-APK analysis, and live authenticated back-end testing (Auth/GoTrue, PostgREST RLS, edge functions, Storage, Realtime).

- **8 findings** — 3 High, 2 Medium, 3 Low — each with a delivered fix.
- Highlights: an OAuth custom-scheme **token-interception account takeover** (fixed by moving to **PKCE**), client-writable shared content, and an orphaned-but-exposed server function.
- **Strong core:** Row-Level Security held under every cross-user, mass-assignment, schema-join, JWT-forgery and privilege-injection test; **not** exposed to the 2025 Supabase missing-RLS mass-exposure class (CVE-2025-48757).

Full sanitized write-up (methodology, findings, remediation, test evidence):

**→ [react-native-supabase-pentest-case-study](https://github.com/sodik-tursunboev/react-native-supabase-pentest-case-study)**

---

*Redacted work samples. Clients, products, and technical exploitation detail are withheld under confidentiality agreements. These materials contain no vulnerability or exploitation detail usable against a live system.*
