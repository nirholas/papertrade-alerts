# Security

Report vulnerabilities privately through GitHub: https://github.com/nirholas/papertrade-alerts/security/advisories/new

## Model

- No wallet connections, no keys, no signing. The service only reads public Papertrade data.
- Ownership is a one-time management token (`ptal_...`). Only its SHA-256 is stored. Lose it and nobody can recover the account.
- Webhook secrets (`whsec_...`) are shown once and used to sign `t=<unix>,v1=<HMAC-SHA256 of "<t>.<body>">`. Reject requests older than 5 minutes.
- Webhook targets must be public https URLs unless `ALLOW_INSECURE_WEBHOOKS=true` (development only). Discord URLs must be on discord.com.
- The Telegram webhook requires the `X-Telegram-Bot-Api-Secret-Token` header (compared in constant time).
- All API strings are rendered with text nodes only, and the CSP forbids inline script and style.
- Alerts are best effort. Never rely on them to protect funds.

<!-- pq-crypto:start -->
## Cryptography and post-quantum readiness

Reviewed 2026-12-10 against NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA), NIST IR 8547 and NSA CNSA 2.0.

| Area | What this repository uses | Quantum status |
|---|---|---|
| Transport (Node.js) | TLS comes from the OpenSSL bundled with Node. `engines.node` is `^22.20.0 \|\| >=24.5.0`. | Node 22.20+ and 24.5+ bundle OpenSSL 3.5, which offers the hybrid X25519MLKEM768 key exchange (X25519 plus ML-KEM-768, FIPS 203) by default. Node 18 and 20 are end of life and bundle OpenSSL 3.0, which cannot negotiate it. |
| EVM keys | EVM accounts and transactions are signed with secp256k1 ECDSA. | Quantum-vulnerable, on the same IR 8547 dates as ECDSA. Only an Ethereum protocol change (for example account abstraction with a post-quantum verifier) can move account keys. |

Dates that apply: NIST IR 8547 (final, October 2026) deprecates quantum-vulnerable signatures and key establishment (RSA, ECDSA, EdDSA, ECDH) after 2030 and disallows them after 2035, and disallows 112-bit symmetric ciphers in 2030. CNSA 2.0 requires quantum-resistant algorithms in new US National Security System acquisitions from 2027-01-01. AES-256 and SHA-256 or stronger keep their security margin against quantum search.

Report a weakness in this section the same way as any other vulnerability. To re-run the scan: `node scripts/pq-scan.mjs <path-to-this-repo>` from [nirholas/three.ws](https://github.com/nirholas/three.ws).
<!-- pq-crypto:end -->
