# Tonic Trading Bot (MVP)

## Security Review

| Item | Details |
| --- | --- |
| Timestamp (UTC) | **2026-05-20 17:15:57 UTC** |
| Audited by LFG Labs | **LFG Labs Security Review** (internal, engineering-focused review; not a formal third‑party certification) |

>**LFG Labs Security Review**

## Executive Summary

This document is a **security-focused assessment** of the current Tonic Trading Bot MVP implementation. The project demonstrates a security-conscious architecture for an MVP, including **AES‑256‑GCM encrypted mnemonic storage**, **environment-isolated secrets**, a **button-first confirmation UX for swaps**, and an **isolated asynchronous worker** pattern for transaction monitoring.

This review is **not** a claim of formal certification, compliance, or penetration testing. It is intended to provide transparent, technically grounded assurance about the controls currently implemented and the hardening roadmap planned for production maturity.

## Risk Score (Internal)

| Metric | Score |
| --- | --- |
| Security Posture Score (MVP) | **8.0 / 10** |
| Confidence Level | **Medium** |

Scoring notes:

- The score reflects **application + infrastructure-layer controls** implemented in this MVP.
- It assumes **recommended operational practices** are followed (private database/queue, restricted secret handling, least-privilege hosting).
- It does not represent ecosystem-level guarantees (Telegram, hosting provider, third-party APIs, or DEX/router behavior).

## Scope

In-scope components reviewed:

- Telegram bot flows: commands, callback routing, session state
- Wallet lifecycle: create/import/export and signing access
- Swap workflow: quote → preview → confirm → submit (DeDust router/direct)
- Transfer workflow: TON + jetton submissions
- Persistence & data model: Prisma + PostgreSQL
- Queueing & workers: Redis/BullMQ and tx monitor worker process
- Runtime/ops entrypoints: HTTP health endpoint and process manager configuration
- Logging approach

Explicitly out of scope:

- Telegram client/device security and retention behavior
- Hosting/VPS hardening beyond code-level patterns
- Third-party services and ecosystem guarantees (DEX/router behavior, token issuers, chain-level events)

## Security Architecture Highlights

- **Encrypted wallet storage (at rest)**: mnemonics are encrypted using **AES‑256‑GCM** with a random IV and stored as an encrypted payload in the database.
- **Environment-isolated secrets**: runtime secrets (bot token, DB/Redis URLs, encryption key, API keys) are loaded via environment variables.
- **Confirmation-first swap UX**: swaps follow a quote/preview step and require explicit user confirmation via inline buttons before submission.
- **Asynchronous processing pattern**: transaction monitoring is designed as a separate worker process using Redis/BullMQ.
- **Modular code structure**: separation between bot UI, services, TON primitives, persistence, and queueing improves auditability and reduces cross-cutting risk.

## Wallet Protection

**Mnemonic encryption**

- Mnemonics are encrypted prior to persistence (AES‑256‑GCM) and decrypted only when required for signing.
- Encryption key material is provided via an environment variable and validated to 32 bytes.

**Operational considerations (MVP-stage)**

- Mnemonic import/export occurs through Telegram chat UX:
  - Import expects 24 words in a single message.
  - Export returns the full mnemonic after an explicit keyword confirmation.
- Key management is currently single-key, and key rotation is a future enhancement.

## Transaction Safety

**Swaps (quote → preview → confirm)**

- The bot generates a quote, displays key parameters (min receive / expected receive), then submits only after “Confirm”.
- Core validation and safety checks include:
  - Non-zero/positive amount checks
  - Balance sufficiency checks for TON buffer and jetton holdings
  - Slippage-aware minimum-out computation

**Transfers**

- Transfers are submitted from a structured message input (destination address, amount, and optional comment).
- As part of the hardening roadmap, a transfer preview/confirm step can align transfers with the swap UX model.

**Monitoring & status tracking**

- Transactions are persisted with a `"submitted"` status and can be queued for monitoring when background processing is enabled.
- The tx-monitor worker is currently a scaffold (“TODO”) and represents an expected MVP-stage incremental enhancement.

## Bot Access Control

- Callback routes are parsed and validated against an allowlist.
- Admin-only operations are designed around a static allowlist.
- User-facing errors are intentionally generalized for misconfiguration and sensitive failure modes.
- Basic in-memory rate limiting is applied for Telegram updates.

## Infrastructure Isolation

- **Database**: Prisma + PostgreSQL with connection string from environment.
- **Queue & workers**: Redis-backed BullMQ queue with a dedicated tx-monitor worker entrypoint.
- **Process separation**: process manager configuration runs app and worker as separate processes.
- **HTTP surface**: Fastify server exposes `/health` and includes basic rate limiting.

## Operational Security Practices

Best-practice recommendations consistent with the current architecture:

- Store runtime secrets in a secret manager or restricted env file (owned by a dedicated user; minimal permissions).
- Ensure PostgreSQL and Redis are private to the host/VPC (not publicly reachable).
- Use separate OS users and principle-of-least-privilege for runtime processes, logs, and backups.

## Logging and Privacy

- Logging uses `pino`.
- As the project matures, adding structured redaction for secrets and sensitive payloads is recommended to further strengthen operational posture.

## Security Roadmap

Planned hardening layers commonly adopted as MVPs mature:

1. Default-off or hardened **mnemonic export** policy in production environments.
2. **Transfer preview + confirm** flow (destination/amount/asset summary before signing).
3. Stronger **address validation/normalization** prior to submission.
4. `pino` **redaction policy** for secrets and sensitive user inputs.
5. **Encryption key rotation** support (`keyId` + multi-key decrypt for staged migration).
6. Implement full **tx monitor worker** confirmation/failure tracking and DB status updates.

## Responsible Usage Notice

This bot performs server-side signing for convenience and UX. Users should:

- Use production deployments only in hardened environments (private DB/Redis, locked-down host).
- Use sensible operational controls for secrets and backups.
- Start with small balances during early MVP rollouts and expand as monitoring, controls, and operational maturity increase.

---
LFG Labs — Internal Security Review  
Generated: 2026-05-20 17:15:57 UTC  
Scope: Tonic Trading Bot MVP Infrastructure & Application Layer Review
