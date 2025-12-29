# Track Record Enclave - Wiki

Welcome to the official documentation for the Track Record Enclave Worker, the trusted computing base of the Track Record platform.

## What is This?

This repository contains the **auditable source code** that runs inside an AMD SEV-SNP hardware-isolated enclave. It processes sensitive trading data with cryptographic proof of integrity.

**Key Features:**
- 🔒 **Zero-Knowledge Architecture** - Individual trades never leave the enclave
- 🛡️ **Hardware Isolation** - AMD SEV-SNP memory encryption
- 📊 **Systematic Snapshots** - Autonomous daily aggregation at 00:00 UTC
- ✅ **Cryptographic Attestation** - Verifiable proof of code integrity
- 🔍 **Fully Auditable** - Every line of code is public

## Documentation

### For Users
- **[FAQ](FAQ)** - Frequently asked questions
- **[Attestation Verification](Attestation-Verification)** - How to verify enclave integrity
- **[Zero-Knowledge Submission Guide](https://github.com/AuditZK/zero-knowledge-aggregator/blob/main/docs/ZERO_KNOWLEDGE_GUIDE.md)** - Maximum security credential submission

### For Developers
- **[README](https://github.com/AuditZK/zero-knowledge-aggregator#readme)** - Architecture overview
- **[Security Policy](https://github.com/AuditZK/zero-knowledge-aggregator/blob/main/SECURITY.md)** - Reporting vulnerabilities
- **[License](https://github.com/AuditZK/zero-knowledge-aggregator/blob/main/LICENSE)** - MIT License

## Architecture Overview

```
┌─────────────────────────────────────────────────┐
│  Enclave Worker (AMD SEV-SNP)                   │
│  ┌───────────────────────────────────────────┐  │
│  │  Daily Scheduler (00:00 UTC)              │  │
│  │  → Fetches trades from exchanges          │  │
│  │  → Aggregates into daily snapshots        │  │
│  │  → Stores only: totalEquity, P&L          │  │
│  └───────────────────────────────────────────┘  │
│                                                  │
│  Individual trades NEVER leave this boundary    │
└─────────────────────────────────────────────────┘
                     │
                     ▼ (Aggregated snapshots only)
          ┌──────────────────┐
          │  API Gateway      │ ← Public access
          └──────────────────┘
```

## Quick Start

1. **Verify Attestation** - Ensure you're communicating with a genuine enclave
   ```bash
   curl -k https://<ENCLAVE_IP>:3050/api/v1/attestation | jq .
   ```

2. **Submit Credentials** - See [Zero-Knowledge Guide](https://github.com/AuditZK/zero-knowledge-aggregator/blob/main/docs/ZERO_KNOWLEDGE_GUIDE.md)

3. **Monitor Snapshots** - Daily snapshots are created automatically at 00:00 UTC

## Security Model

| Layer | Protection |
|-------|-----------|
| **Hardware** | AMD SEV-SNP memory encryption |
| **Network** | TLS with certificate binding to attestation |
| **Application** | E2E encryption (optional, recommended) |
| **Data** | Zero-knowledge - no individual trades exposed |
| **Audit** | Rate-limited syncs prevent cherry-picking |

## Support

- **Security Issues**: Report to security@auditzk.com (see [SECURITY.md](https://github.com/AuditZK/zero-knowledge-aggregator/blob/main/SECURITY.md))
- **General Questions**: Open an [issue](https://github.com/AuditZK/zero-knowledge-aggregator/issues)
- **Contact**: support@auditzk.com

## Contributing

This is production-critical security infrastructure. Contributions welcome but thoroughly reviewed.

1. Fork the repository
2. Create a feature branch
3. Submit a pull request with detailed description
4. Pass security review

---

**License**: MIT | **Platform**: Track Record | **Technology**: AMD SEV-SNP
