# Fluxus × Riverly — Information Asset & Risk Register

**Prepared for:** ISO 27001 vendor risk-assessment session (ISO consultant + Fluxus as technology vendor for Riverly)
**Vendor:** Fluxus (technology partner building and operating the Riverly platform)
**Client / product owner:** Riverly (licensed fintech brand)
**Owner of this document:** Yerins Abraham (Backend & Cloud Lead, Fluxus)
**Date:** 15 July 2026
**Classification:** Confidential — internal / assessor use only

---

<a id="top"></a>

## Table of Contents

- [0. How to use this in the meeting](#0-how-to-use-this-in-the-meeting)
- [1. Scope and the Fluxus–Riverly boundary](#1-scope-and-the-fluxusriverly-boundary)
- [2. Team and custodian roster](#2-team-and-custodian-roster)
- [3. Information Asset Register](#3-information-asset-register)
  - [3A. Applications we are building](#3a-applications-we-are-building-owned-by-fluxus-hosted-for-riverly)
  - [3B. Infrastructure & platform assets](#3b-infrastructure--platform-assets-fluxus-operated-aws)
  - [3C. Data assets](#3c-data-assets-what-we-hold-about-people)
  - [3D. Third-party services / sub-processors](#3d-third-party-services--sub-processors-external-software-we-use)
  - [3E. Development & operational tooling](#3e-development--operational-tooling)
- [4. Data classification scheme](#4-data-classification-scheme-say-this-if-asked-how-do-you-classify-data)
- [5. Key data flows](#5-key-data-flows-one-line-each-for-the-how-does-data-move-question)
- [6. Risk Register](#6-risk-register)
- [7. Current security posture](#7-current-security-posture-lead-with-this--what-we-already-do)
- [8. Prioritised mitigation roadmap](#8-prioritised-mitigation-roadmap-the-what-will-you-do-about-it-answer)
- [9. Meeting Q&A prep](#9-meeting-qa-prep--likely-questions-and-crisp-answers)
- [10. Before the meeting — verify these](#10-before-the-meeting--verify-these-dont-state-as-fact-until-checked)

---

## 0. How to use this in the meeting

The consultant asked for four things. This document answers each, in order:

1. **Information assets** — the software/applications we use and are building → [§3](#3-information-asset-register)
2. **Custodians** — who owns and is accountable for each asset → [§3](#3-information-asset-register) + [§2](#2-team-and-custodian-roster)
3. **Associated risks** → [§6 Risk Register](#6-risk-register)
4. **Advice on mitigation** → [§6 Risk Register](#6-risk-register) (per-risk) + [§8 Mitigation roadmap](#8-prioritised-mitigation-roadmap-the-what-will-you-do-about-it-answer)

Two ground rules for how you present it:

- **Be candid about risk.** A risk assessment is *supposed* to surface risks. Naming them, with a mitigation and an owner, is what a mature vendor looks like — not weakness. We already run an internal security audit and just closed a batch of cloud gaps (15 Jul); lead with that posture.
- **Don't over-claim.** Items marked **⚠️ confirm** below are things to verify before stating as fact. Don't assert a control is in place if it isn't — the consultant will ask for evidence.

[↑ Back to top](#top)


---

## 1. Scope and the Fluxus–Riverly boundary

**Fluxus is the technology vendor.** We design, build, host, and operate the Riverly platform on Riverly's behalf. Riverly holds the financial licence/brand and the customer relationship; Fluxus holds the engineering and the cloud environment.

**What is in scope for this assessment:** the applications Fluxus builds (backend, mobile, web), the AWS cloud environment we operate, the customer/KYC data we process, the third-party providers we integrate, and our development/operations tooling.

**What sits with Riverly / third parties (note the boundary):** the CBN licensing and regulatory registration, the commercial relationships with banking-rail providers, and end-customer conduct. Fluxus is effectively a **data processor** operating on the platform; several named providers below are **sub-processors**.

[↑ Back to top](#top)


---

## 2. Team and custodian roster

| Person | Role | GitHub handle(s) | Primary custodianship |
|---|---|---|---|
| **Yerins Abraham** | Backend & Cloud/Security Lead (Fluxus) | `Yerinsfluxus`, `adnalabs` | Backend API, AWS account, secrets, security posture |
| **Tolu** | Mobile Lead (Fluxus) | `oltoch` | Personal app, Business (SME) app |
| **Sarah** | Web/Frontend (Fluxus) | `thesarahoba` | Admin dashboard, landing page, corporate-banking web |
| **Fatai** | Finance/Management + Backend contributor | `Phataii`, `fatai-sanni` | Core-banking (CBS) liaison; backend contributor (~120 commits) |
| **Femi** | Product Manager | — | Product decisions, this vendor-assessment relationship |
| Milluher | Landing-page contributor | `Milluher` | Landing page (secondary) — **⚠️ confirm role** |

> **Key-person / bus-factor note:** most assets have a *single* primary custodian (backend = Yerins, mobile = Tolu, web = Sarah). This is normal for our size but is itself a risk — see [R-11](#6-risk-register).

[↑ Back to top](#top)


---

## 3. Information Asset Register

Classification key: **Critical** (customer funds / regulated PII / signing keys), **High** (PII, credentials, source), **Medium** (internal config/ops), **Low** (public/marketing).

### 3A. Applications we are building (owned by Fluxus, hosted for Riverly)

| # | Asset | Repo | Tech | Custodian | Classification | Notes |
|---|---|---|---|---|---|---|
| A1 | **Backend API** (core platform) | `riverly_backend` | .NET 8 / C# | Yerins (Fatai contrib.) | **Critical** | Auth, wallets, transfers, KYC, ledger. Holds/moves money; processes all PII. This repo. |
| A2 | **Personal mobile app** | `riverly_mobile` | Flutter / Dart | Tolu | **High** | Consumer iOS/Android. Stores session tokens, biometric secrets on device. |
| A3 | **Business (SME) mobile app** | `riverly_business` | Flutter / Dart | Tolu | **High** | SME iOS/Android. |
| A4 | **Admin dashboard** | `admin-dashboard` | TypeScript (web, Vercel) | Sarah | **Critical** | Privileged internal ops — KYB approval, user management, fee/offer config. Admin access = high blast radius. |
| A5 | **Corporate-banking web app** | `riverly-cooperate-banking` | TypeScript (web, Vercel) | Yerins + Sarah | **High** | Corporate internet banking (maker-checker approvals). |
| A6 | **Landing/marketing page** | `riverly-landing-page` | TypeScript (web, Vercel) | Sarah | **Low** | Public marketing. No customer data. |

### 3B. Infrastructure & platform assets (Fluxus-operated, AWS)

| # | Asset | Detail | Custodian | Classification |
|---|---|---|---|---|
| I1 | **AWS account** | `riverly-live` (132597214585), region eu-north-1 | Yerins | **Critical** |
| I2 | **Production database** | RDS PostgreSQL `riverly-prod-db` | Yerins | **Critical** — all customer + transaction data |
| I3 | **Staging database** | RDS PostgreSQL `riverly-staging-db` (holds *real* original accounts) | Yerins | **High** |
| I4 | **Document storage** | S3 `riverly-prod-assets` / `riverly-staging-assets` — KYC docs, selfies, statements | Yerins | **Critical** — regulated PII |
| I5 | **Secrets store** | AWS Secrets Manager `riverly/production/config`, `riverly/staging/config` | Yerins | **Critical** — all API keys, DB creds, JWT secret |
| I6 | **Compute** | ECS Fargate (`riverly-cluster-prod`, `-0`) behind ALBs | Yerins | High |
| I7 | **Cache / session state** | ElastiCache Redis (OTP, rate-limit, lockout state) | Yerins | High |
| I8 | **Signing key** | `Jwt:Secret` (HS256, signs all customer + admin tokens) | Yerins | **Critical** — single key, see [R-06](#6-risk-register) |
| I9 | **Monitoring/audit** | CloudWatch, GuardDuty, CloudTrail (all added 15 Jul), SNS alerts | Yerins | Medium |

### 3C. Data assets (what we hold about people)

| # | Data asset | Where | Protection today | Classification |
|---|---|---|---|---|
| D1 | **BVN** | RDS (`KycVerification`), SME profile | AES-encrypted (main record); SME proprietor BVN plaintext (**⚠️ gap, [R-02](#6-risk-register)**) | **Critical** |
| D2 | **NIN** | RDS | **Plaintext** — encryption field exists but unused (**gap, [R-02](#6-risk-register)**) | **Critical** |
| D3 | **KYC documents & liveness selfies** | S3 (private, presigned-URL access) | Encrypted at rest (SSE-S3), private ACL | **Critical** |
| D4 | **Identity PII** (name, phone, email, DOB, address) | RDS | Plaintext at rest (RDS-level encryption); TLS in transit | **High** |
| D5 | **Credentials** (passwords, PINs, biometric) | RDS / Redis | BCrypt-hashed | **Critical** |
| D6 | **Transaction & ledger data** | RDS | Plaintext (normal for banking); masked in audit log | **Critical** |
| D7 | **Audit / security logs** | CloudWatch, `PaymentAuditLog` table | Masked (audit table); PII redaction in provider logs added 15 Jul | High |

### 3D. Third-party services / sub-processors (external software we use)

| # | Provider | Purpose | Data it touches | Sandbox/Live separation | Custodian |
|---|---|---|---|---|---|
| T1 | **Providus / XpressWallet** | NUBAN wallets, transfers, name enquiry | Account numbers, names, transactions | ✅ separated | Yerins |
| T2 | **Anchor** | KYB, business accounts, NIP transfers, bill payments | Business PII, BVN, transactions | ✅ sandbox/live | Yerins |
| T3 | **Dojah** | KYC — BVN/NIN verification, liveness | **BVN, NIN, names, DOB** (high) | ⚠️ same live keys in staging+prod ([R-13](#6-risk-register)) | Yerins |
| T4 | **Sendchamp** | OTP via SMS/WhatsApp | Phone numbers, OTP codes | ⚠️ one live key company-wide | Yerins |
| T5 | **Resend** | Transactional email | Email addresses, names | ✅ separate keys | Yerins |
| T6 | **Firebase Cloud Messaging** | Push notifications | Device tokens | Shared project | Tolu / Yerins |
| T7 | **AWS** | Hosting, storage, secrets (see §3B) | Everything | ✅ separate accounts/paths | Yerins |
| T8 | **Liberty Core Banking / Vantage** | Core-banking ledger | Account/transaction data | Stubbed — not live in either env (**⚠️ confirm**) | Fatai / Yerins |
| T9 | **Lira** | AI customer support chat | Chat content (may include PII users type) | Test/live keys separated | Yerins |
| T10 | **Vercel** | Hosting for web apps (A4, A5, A6) | Frontend; admin session tokens in browser | — | Sarah |
| T11 | **GitHub (DRPFL-RIVERLY org)** | Source-code hosting | All source code | Private repos | Yerins |

### 3E. Development & operational tooling

| # | Asset | Purpose | Custodian | Notes |
|---|---|---|---|---|
| O1 | GitHub Actions CI/CD | Build + deploy (OIDC to AWS, no static keys) | Yerins | gitleaks secret scanning, Dependabot enabled |
| O2 | Dependabot / gitleaks | Dependency + secret scanning | Yerins | On PRs + weekly |
| O3 | Local developer machines | Hold source, AWS profiles, dev secrets | Each engineer | **⚠️ endpoint policy to confirm ([R-10](#6-risk-register))** |

[↑ Back to top](#top)


---

## 4. Data classification scheme (say this if asked "how do you classify data")

| Level | Examples | Handling |
|---|---|---|
| **Critical** | BVN, NIN, KYC docs, funds/ledger, signing keys, credentials | Encrypt at rest + in transit; least-privilege; masked in logs; access audited |
| **High** | Name/phone/email/address, source code, admin sessions | Encrypt in transit; access-controlled; not exposed publicly |
| **Medium** | Internal config, non-secret env values, ops runbooks | Internal-only |
| **Low** | Marketing/landing content | Public |

[↑ Back to top](#top)


---

## 5. Key data flows (one-line each, for the "how does data move" question)

- **Onboarding/KYC:** Mobile app → Backend API → Dojah (BVN/NIN verify) → BVN stored AES-encrypted in RDS; documents/selfies → S3 (private).
- **Wallet/account creation:** Backend → Providus (Personal) / Anchor (SME) → NUBAN stored in RDS.
- **Money movement:** App → Backend (PIN + server-side name-enquiry + limits + idempotency) → Providus/Anchor → ledger in RDS; inbound confirmations via **HMAC-verified** webhooks.
- **OTP:** Backend → Sendchamp (SMS/WhatsApp); code stored BCrypt-hashed in Redis.
- **Admin ops:** Admin dashboard (Vercel) → Backend admin endpoints (JWT RBAC; some legacy shared-key — [R-04](#6-risk-register)).
- **Secrets:** never in code → AWS Secrets Manager → injected into ECS at runtime.

[↑ Back to top](#top)


---

## 6. Risk Register

Likelihood (L) and Impact (I): H/M/L. "Residual" = risk remaining *after* current controls. Every row has a mitigation and an owner.

| ID | Risk | L | I | Current controls | Residual | Mitigation (owner) |
|---|---|---|---|---|---|---|
| **R-01** | **Sub-processor breach** — Dojah/Anchor/Providus process BVN/NIN/financial data; a breach there exposes our customers | L | H | Reputable providers; TLS; scoped API keys; sandbox/live separation | **Medium** | Data-processing agreements + security attestations on file for each provider; minimise data sent; annual review (Yerins/Femi) |
| **R-02** | **PII at rest not fully encrypted** — NIN plaintext; SME proprietor BVN plaintext | M | H | Main BVN AES-encrypted; RDS encryption-at-rest; S3 SSE | **High** | Encrypt NIN + SME BVN via existing `EncryptionService`; move to AES-GCM + KMS (Yerins) |
| **R-03** | **Cross-org access (IDOR)** in corporate module — one org can read another's UBO PII / invites | M | H | Personal/SME properly scoped; issue is 2 corporate endpoints | **High** | Add caller-membership check on the two endpoints (Yerins) — small fix |
| **R-04** | **Privileged admin via shared static key** — destructive admin ops (wipe, bulk-fund) behind one shared `X-Admin-Key` | M | H | JWT RBAC on most admin; key constant-time compared; investment mutations already require SuperAdmin JWT | **High** | Migrate all admin mutations to per-user SuperAdmin JWT; retire the shared key (Yerins) |
| **R-05** | **No MFA for admin/privileged accounts** | M | H | Strong password policy; lockout; admin token-versioning (instant revoke) | **Medium-High** | Add TOTP MFA to admin login (Yerins/Sarah) |
| **R-06** | **Single JWT signing key** signs all customer *and* admin tokens; leak = mint any identity | L | H | Key in Secrets Manager; rotation runbook exists | **Medium** | Separate admin signing key or move to RS256/KMS; dual-signing rotation (Yerins) |
| **R-07** | **Cloud account compromise** (IAM keys / secrets) | L | H | OIDC CI (no static CI keys); Secrets Manager; **GuardDuty + CloudTrail + dangerous-event alerts added 15 Jul** | **Medium** | Retire long-lived app IAM keys → task role; least-privilege role split; MFA on all IAM users (Yerins) |
| **R-08** | **No external penetration test yet** — unknown-unknowns | M | M | Internal audit done; OWASP-mapped; controls verified | **Medium** | Commission external pen test before scaling volume (Femi budget / Yerins) |
| **R-09** | **Data retention/deletion gap (NDPR)** — no PII purge/erasure or retention policy | M | M | Status flags exist; S3 private | **Medium** | Build retention + data-subject erasure/export; document policy (Yerins/Femi) |
| **R-10** | **Endpoint / developer-machine risk** — laptops hold source, AWS profiles, dev secrets | M | M | Small trusted team; secrets not in repo | **Medium** | Disk encryption, screen-lock, EDR policy; rotate on departure (Femi/Yerins) |
| **R-11** | **Key-person / bus-factor** — single custodian per asset | M | M | Documentation; shared repo access | **Medium** | Cross-train a backup per asset; document runbooks (Femi) |
| **R-12** | **Single-region dependency** (eu-north-1) — availability | L | M | RDS managed backups (**⚠️ confirm retention**); multi-AZ (**⚠️ confirm**) | **Medium** | Confirm multi-AZ + backup retention; document DR/RTO-RPO (Yerins) |
| **R-13** | **Shared live provider keys across staging & prod** (Dojah, Sendchamp) — staging incident touches real provider paths | M | M | Separate AWS/DB/S3 per env | **Medium** | Separate provider keys per environment where the provider supports it (Yerins) |
| **R-14** | **Mobile app client-side risk** — token/biometric storage, rooted devices | M | M | Biometric secret device-bound + hashed | **Medium** | Secure storage, root/jailbreak detection, cert pinning (Tolu) |
| **R-15** | **Business continuity / incident response** — no formal IR or breach-notification playbook | M | M | Alerting now live (15 Jul); rotation runbook exists | **Medium** | Write IR plan + 72h breach-notification playbook (Femi/Yerins) |

[↑ Back to top](#top)


---

## 7. Current security posture (lead with this — what we already do)

**Already in place and verifiable:**
- BCrypt for all passwords/PINs/tokens; crypto-RNG OTPs; per-identity lockout + rate limiting.
- HMAC-verified, fail-closed inbound money webhooks (Providus, Anchor); server-side name-enquiry on transfers; idempotency on money movement.
- BVN encrypted at rest; S3 documents private with presigned URLs; secrets in AWS Secrets Manager; CI/CD via OIDC (no static keys); gitleaks + Dependabot.
- Environment separation (separate AWS account paths, DBs, clusters per env).

**Closed on 15 July 2026 (show this as momentum):**
- Cloud monitoring/detection/audit: SNS alerting, 8 CloudWatch alarms, GuardDuty (findings→alerts), multi-region CloudTrail with dangerous-event alerting.
- Staging load-balancer TLS hardened (TLS 1.3/1.2 policy) + HTTP→HTTPS redirect.
- Write-side PII log redaction implemented (pending deploy).

**Reference documents (we can share under NDA):** internal security audit (OWASP-mapped), ISO 27001 controls inventory, cloud logging/alerting plan, JWT-rotation runbook, environment/credentials matrix.

[↑ Back to top](#top)


---

## 8. Prioritised mitigation roadmap (the "what will you do about it" answer)

**Now / this sprint (code, low effort, high value):**
1. Fix the 2 corporate IDOR endpoints ([R-03](#6-risk-register)).
2. Encrypt NIN + SME proprietor BVN ([R-02](#6-risk-register)).
3. Deploy the PII-log-redaction build, then raise log retention to 365 days.

**Near term (this month):**
4. Retire shared admin key → SuperAdmin JWT; add admin MFA ([R-04](#6-risk-register), [R-05](#6-risk-register)).
5. Retire long-lived app IAM keys → ECS task role; MFA on IAM users ([R-07](#6-risk-register)).
6. Data-processing agreements + security attestations from each sub-processor ([R-01](#6-risk-register)).

**Before scaling volume:**
7. External penetration test ([R-08](#6-risk-register)).
8. NDPR retention/erasure + incident-response & breach-notification playbooks ([R-09](#6-risk-register), [R-15](#6-risk-register)).
9. Separate signing keys / RS256 ([R-06](#6-risk-register)); per-env provider keys ([R-13](#6-risk-register)); DR documentation ([R-12](#6-risk-register)).

[↑ Back to top](#top)


---

## 9. Meeting Q&A prep — likely questions and crisp answers

**"List your information assets and who owns them."**
→ Six applications (backend, two mobile apps, admin dashboard, corporate-banking web, landing page), the AWS cloud environment, the customer/KYC data, eleven third-party providers, and our CI/CD tooling. Custodians: backend + cloud = Yerins; mobile = Tolu; web = Sarah; CBS = Fatai. See [§3](#3-information-asset-register).

**"Who are your sub-processors and what data do they see?"**
→ Dojah (BVN/NIN/liveness), Providus & Anchor (accounts/transfers), Sendchamp (phone/OTP), Resend (email), AWS (hosting/storage of everything), Firebase (push), Vercel (web hosting), GitHub (code), Lira (support chat). Table in [§3D](#3d-third-party-services--sub-processors-external-software-we-use).

**"How is sensitive data protected?"**
→ TLS in transit; BVN encrypted at rest; KYC docs in private encrypted S3 with short-lived presigned URLs; credentials BCrypt-hashed; secrets in AWS Secrets Manager. **Honest gap:** NIN and SME proprietor BVN are not yet field-encrypted — fix is scheduled ([R-02](#6-risk-register)).

**"What are your top risks?"**
→ Sub-processor exposure of PII, the NIN/BVN encryption gap, two corporate access-control bugs, the shared admin key, and no MFA on admin yet. Each has a mitigation and an owner — [§6](#6-risk-register).

**"Have you had a penetration test?"**
→ Not yet externally — we run an internal OWASP-mapped audit and just closed a cloud-monitoring gap. External pen test is on the roadmap before we scale volume ([R-08](#6-risk-register)). *(Don't claim a pen test we haven't had.)*

**"What happens if AWS or a provider goes down / is breached?"**
→ Alerting now notifies us (GuardDuty/CloudTrail/CloudWatch, added 15 Jul). Formal DR and incident-response playbooks are being written — that's a known gap we're closing ([R-12](#6-risk-register), [R-15](#6-risk-register)).

**"How do you control who can deploy / access production?"**
→ CI/CD deploys via GitHub OIDC (no static keys); production deploy is manual, reviewer-gated, with a pre-deploy DB snapshot. AWS access is limited to the cloud custodian. **To improve:** MFA on all IAM users and least-privilege role split ([R-07](#6-risk-register)).

**"Do you have data-processing agreements with your providers?"**
→ **⚠️ confirm before answering.** If we don't have signed DPAs with each sub-processor, say "we're formalising DPAs with each provider as part of this programme" — don't claim signed agreements that don't exist.

[↑ Back to top](#top)


---

## 10. Before the meeting — verify these (don't state as fact until checked)

- **⚠️ RDS multi-AZ + automated backup retention** — confirm in AWS console (relates to [R-12](#6-risk-register)).
- **⚠️ Signed DPAs / security attestations** with Dojah, Anchor, Providus, Sendchamp, AWS, Vercel, Lira.
- **⚠️ Liberty CBS** — confirm current status (stubbed vs live) with Fatai.
- **⚠️ Milluher's role** on the landing page.
- **⚠️ MFA status** on AWS IAM users and GitHub org.
- **⚠️ Whether any DPA/retention policy already exists** on Riverly's side that you can reference.

---

[↑ Back to top](#top)

---

*Prepared 15 July 2026 for the Fluxus × Riverly vendor risk-assessment session. Reflects the platform and cloud state as of this date. Companion documents: `iso27001-security-controls.md`, `security-audit.md`, `cloud-logging-security-alerting-plan.md`, `environment-credentials.md`.*
