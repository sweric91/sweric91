### Hi, I'm Sungwoo Eric Ann

**Finance Technology Application Manager · Technical Program Manager (TPM)**

Enterprise financial systems · Regulatory reporting controls · Cloud & AI automation

---

## Snapshot

Application Manager and technical program leader with hands-on ownership of mission-critical
banking platforms and regulatory reporting delivery. I work between engineering, vendors and
business owners — turning regulatory obligations into deterministic controls, release
governance and verifiable audit evidence.

| What I bring | Evidence |
| --- | --- |
| **Regulatory Reporting & Controls** | End-to-end delivery and governance for OTC derivatives reporting, IFRS 9, ICOFR/SOX and audit readiness |
| **Technical Program & Vendor Delivery** | Cross-functional execution, release governance and management of 20+ vendor resources across mission-critical banking platforms |
| **Cloud & Practical AI Automation** | Resilient AWS-aligned architectures and automation of everyday engineering, reporting and operational workflows |
| **Hands-on Data Engineering** | Java 25+ tooling (standard library only) for decimal-exact reconciliation, audit-trail generation and tamper-evident hashing |

---

## Featured Project — [reg-data-quality-checker](https://github.com/sweric91/reg-data-quality-checker)

A compact, zero-dependency Java 25+ toolkit that turns **Regulatory Reporting · Reconciliation ·
Control Governance** into a working, testable control — and shows how I design and operate one.

- **Regulatory reporting** — 23 declarative detective rules over trade-level and summary
  datasets (schema, type, domain, threshold, uniqueness, ledger-to-summary tie-out), with an
  explicit `ERROR` (block submission) vs `WARNING` (correct by T+1) severity model.
- **Reconciliation** — group-level tie-outs per `(portfolio, currency)` on
  `BigDecimal` arithmetic with a 50-digit `MathContext` (never binary float), including a zero-tolerance (`0.00`)
  IFRS 9 profile.
- **Control governance** — effective-dated JSON profiles for OTC trade reporting, IFRS 9
  ledger reconciliation and SOX/ICOFR audit evidence (`configs/`), versioned and recorded in
  every report's `parameters`.
- **Audit evidence** — deterministic `audit_report.md` / `audit_report.json` with input
  SHA-256 fingerprints and a canonical `report_sha256` verifiable with one command.
- **Operating model** — design decisions written as ADRs (`docs/ADR.md`) and a TPM gate
  runbook (`docs/TPM_RUNBOOK.md`) covering T+0/T+1 deadlines, ERROR triage, vendor feed
  failures and evidence retention.
- **Engineering rigor** — JDK 25+ (LTS) standard library only at runtime, 125 JUnit 5 unit and
  property/fuzz tests, and GitHub Actions CI on Java 25 (plus a javac-only build).

---

## Credentials & Education

- **M.S. in IT Management**
- **AWS Well-Architected Proficient** (Credly Verified)
- **PMI Generative AI Overview for Project Managers**

## Tech & Domains

`Java` · `SQL` · `AWS` · `Regulatory Reporting` · `Reconciliation` · `Control Governance` · `OTC Derivatives Reporting` · `IFRS 9` · `SOX / ICOFR` · `IT Governance` · `Vendor & Program Management` · `Git & GitHub`

## Connect

- [LinkedIn](https://www.linkedin.com/in/sungwoo-eric-ann-37448821a/)
