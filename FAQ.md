# Frequently Asked Questions

## General Questions

### What is this repository?

This is the **Trusted Computing Base (TCB)** of the Track Record platform. It contains the auditable source code that runs inside an AMD SEV-SNP hardware-isolated enclave to process trading data with zero-knowledge guarantees.

**Purpose**: Aggregate trading performance data while keeping individual trades confidential through hardware isolation.

### Why is the code public?

**Transparency = Trust**. By making the enclave code public:
- Security researchers can audit for vulnerabilities
- Users can verify exactly what code is running via attestation
- The community can propose improvements
- Cryptographic proofs ensure the running code matches the public source

### What exchanges are supported?

**Crypto Exchanges:**
- Binance
- Bitget
- MEXC
- Coinbase

**Traditional Brokers:**
- Interactive Brokers (IBKR)
- Alpaca Markets

## Security & Privacy

### How does zero-knowledge architecture work?

**Three-layer guarantee:**

1. **Hardware Isolation** - AMD SEV-SNP encrypts enclave memory. Even the VPS host cannot read it.
2. **Data Minimization** - Only aggregated daily snapshots (total equity, P&L) leave the enclave. Individual trades stay inside.
3. **Attestation** - Cryptographic proof that the running code matches the public source code.

**Result**: The API Gateway (and anyone who compromises it) sees ONLY daily summaries, never individual trades or prices.

### Can Track Record see my individual trades?

**No.** Here's why:

1. Your trades are fetched inside the hardware-encrypted enclave
2. The enclave aggregates them into daily snapshots
3. Only the snapshots cross the enclave boundary
4. Individual trades are discarded after aggregation

**Even if**:
- ❌ The VPS is compromised → Encrypted memory blocks access
- ❌ The database is leaked → Only contains aggregated snapshots
- ❌ The API Gateway is hacked → Only receives daily summaries

### How do I verify the enclave is genuine?

Follow the **[Attestation Verification Guide](Attestation-Verification)**. In summary:

1. Fetch the attestation report: `curl -k https://<ENCLAVE_IP>:3050/api/v1/attestation`
2. Verify AMD signature (`vcekVerified: true`)
3. Check measurement matches public build
4. Confirm TLS certificate is bound to attestation

This proves you're talking to genuine AMD hardware running the audited code.

### What if someone steals my API keys?

**Defense in depth:**

1. **E2E Encryption (Recommended)**: Even if TLS is broken, your credentials are encrypted end-to-end to the enclave's public key
2. **TLS with Attestation**: TLS certificate is cryptographically bound to the enclave
3. **Read-Only Permissions**: Use exchange API keys with read-only permissions (no trading/withdrawal)
4. **Rate Limiting**: Enclave enforces 23-hour cooldowns to prevent abuse

**Best practice**: Submit credentials using E2E encryption (see [Zero-Knowledge Guide](https://github.com/AuditZK/zero-knowledge-aggregator/blob/main/docs/ZERO_KNOWLEDGE_GUIDE.md)).

## Technical Details

### What is AMD SEV-SNP?

**AMD Secure Encrypted Virtualization - Secure Nested Paging**

A CPU feature that:
- Encrypts VM memory with a hardware key (AES-128)
- Prevents the hypervisor from reading enclave RAM
- Provides cryptographic attestation of the running code
- Protects against physical memory attacks

**Trust model**: You trust AMD's silicon (audited by security researchers), not the VPS provider.

### How does systematic snapshot prevention work?

**Problem**: Users could cherry-pick when to sync (e.g., only on winning days)

**Solution - Three mechanisms**:

1. **Autonomous Scheduler**: The enclave scheduler runs at 00:00 UTC daily, independent of user requests
2. **Rate Limiter**: Manual syncs are rate-limited to 23 hours cooldown per user/exchange
3. **Audit Trail**: Every sync is logged in `sync_rate_limit_logs` with timestamps

**Result**: An auditor can verify snapshots were taken systematically, not selectively.

### What is the Trusted Computing Base (TCB) size?

**~5,300 lines of code** (20 files)

**Why so small?**
- Smaller attack surface
- Easier to audit
- Higher confidence in security
- Faster review process

**What's included**:
- Encryption/decryption services
- Exchange API connectors (CCXT, IBKR, Alpaca)
- Snapshot aggregation logic
- Rate limiter & scheduler
- gRPC server

**What's excluded**:
- Frontend (not in enclave)
- API Gateway (not in enclave)
- Analytics (not in enclave)

## Operations

### How often are snapshots created?

**Automatically at 00:00 UTC daily** for all active users.

**Manual sync**:
- Available via gRPC API
- Rate-limited to 23-hour cooldown
- Recorded in audit logs

### What happens if an exchange is down?

The enclave gracefully handles failures:
1. Retry with exponential backoff
2. Log the error (without sensitive data)
3. Continue with other exchanges
4. Skip the snapshot for that exchange/day
5. Resume on next scheduled sync

### Can I delete my data?

**Yes**. Contact support@auditzk.com with:
- Your user UID
- Reason for deletion (optional)

Your data will be deleted within 7 days per GDPR/CCPA compliance.

**What gets deleted**:
- Encrypted credentials
- Daily snapshots
- Audit logs

**What's retained** (anonymized):
- Security logs (IP addresses hashed)
- Performance metrics (no user linkage)

## Development

### Can I run this locally?

**Yes**, for development/testing:

```bash
git clone https://github.com/AuditZK/zero-knowledge-aggregator.git
cd zero-knowledge-aggregator
npm install
npm run dev
```

**Note**: Local mode skips SEV-SNP attestation (not production-ready).

### How do I contribute?

1. **Read** [SECURITY.md](https://github.com/AuditZK/zero-knowledge-aggregator/blob/main/SECURITY.md)
2. **Fork** the repository
3. **Create** a feature branch (`feature/my-improvement`)
4. **Test** thoroughly (add tests for new code)
5. **Submit** PR with detailed description
6. **Security review** required for merge

**Focus areas**:
- Security improvements
- New exchange integrations
- Performance optimizations
- Documentation enhancements

### What's the release process?

1. **Code Review** - 2+ maintainers approve
2. **Security Audit** - For critical changes
3. **Build** - Reproducible build in clean environment
4. **Measurement** - Record code hash (for attestation)
5. **Deploy** - Rolling deployment to enclave VMs
6. **Verify** - Attestation confirms new code

## Troubleshooting

### Attestation verification fails

**Check**:
1. Is the enclave reachable? `curl -k https://<ENCLAVE_IP>:3050/health`
2. Is AMD SEV-SNP enabled on the VM?
3. Did you use the correct endpoint? `/api/v1/attestation`

**Common causes**:
- Enclave restarted (new TLS cert generated, re-fetch attestation)
- Network firewall blocking port 3050
- VM doesn't support SEV-SNP

### Credential submission fails

**Error: "E2E decryption failed"**
- Check ephemeral public key format (PEM)
- Verify AES-GCM tag is correct
- Ensure ciphertext hex encoding is valid

**Error: "Rate limit exceeded"**
- Wait 23 hours since last sync
- Check audit log: `curl https://<API>/api/v1/sync-logs/<user_uid>`

### My snapshots are missing

**Check**:
1. Was the exchange connection active? (credentials valid)
2. Did the scheduler run? (check enclave logs at 00:00 UTC)
3. Was there an exchange API outage?
4. Rate limit triggered?

**Contact support@auditzk.com** if issue persists.

## Compliance & Legal

### Is this GDPR/CCPA compliant?

**Yes**. Users have rights to:
- **Access** their data (daily snapshots)
- **Delete** their data (7-day deletion)
- **Export** their data (JSON format)
- **Restrict** processing (pause syncs)

### What data is collected?

**Inside Enclave** (encrypted, never exposed):
- Exchange API credentials (encrypted at rest)
- Trading history (discarded after aggregation)

**Outside Enclave** (stored in database):
- User UID (pseudonymous identifier)
- Daily equity snapshots (aggregated data only)
- Sync timestamps (for audit trail)

**Never collected**:
- Email addresses (handled by API Gateway)
- Payment info (handled by payment processor)
- Individual trade details

### Who can access my data?

**Inside Enclave**:
- Only the enclave code (verified by attestation)
- Not the VPS provider
- Not Track Record engineers
- Not database administrators

**Outside Enclave** (aggregated snapshots):
- You (via API)
- Track Record platform (to display charts)

### What happens if Track Record shuts down?

**Your data**:
- Database snapshots can be exported (open format)
- Credentials remain encrypted (you keep your API keys)

**The code**:
- MIT licensed, freely usable
- Can be self-hosted
- Community can fork and maintain

---

**More questions?** Open an [issue](https://github.com/AuditZK/zero-knowledge-aggregator/issues) or email support@auditzk.com
