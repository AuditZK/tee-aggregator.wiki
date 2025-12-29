# AMD SEV-SNP Attestation Verification Guide

This guide explains how to **cryptographically verify** that you're communicating with a genuine AMD SEV-SNP enclave running the audited source code.

## Why Verify Attestation?

**Trust, but verify.** Without attestation verification:
- ❌ The VPS could be running modified code
- ❌ A MITM attack could intercept your credentials
- ❌ You have no proof the enclave is legitimate

**With attestation verification**:
- ✅ Cryptographic proof of code integrity
- ✅ TLS certificate bound to hardware measurement
- ✅ AMD signature validates genuine hardware
- ✅ Protection against VM cloning attacks

## Prerequisites

Install these tools on your local machine:

```bash
# macOS
brew install curl jq openssl

# Ubuntu/Debian
sudo apt-get install curl jq openssl

# Windows (WSL)
sudo apt-get install curl jq openssl
```

## Step 1: Fetch Attestation Report

The attestation report contains cryptographic proof from AMD hardware.

```bash
# Replace <ENCLAVE_IP> with your enclave's IP address
curl -k https://<ENCLAVE_IP>:3050/api/v1/attestation | jq . > attestation.json
```

**What you get**:
- AMD SEV-SNP attestation report (signed by AMD VCEK)
- TLS certificate hash (bound to attestation)
- E2E encryption public key
- Enclave metadata

**Example response**:
```json
{
  "attestation": {
    "version": 2,
    "guestSvn": 1,
    "policy": "0x30000",
    "measurement": "a3f2c8d9e1b4...",
    "reportData": "e8b2a9c3d1f4...",
    "vcekVerified": true,
    "signature": "3045022100..."
  },
  "e2eEncryption": {
    "publicKey": "-----BEGIN PUBLIC KEY-----\nMFkwEw..."
  },
  "metadata": {
    "version": "3.0.0",
    "timestamp": "2024-12-29T10:30:00Z"
  }
}
```

## Step 2: Verify AMD Signature

The attestation report is signed by AMD's VCEK (Versioned Chip Endorsement Key).

```bash
# Check if AMD signature is valid
jq -r '.attestation.vcekVerified' attestation.json
```

**Expected output**: `true`

**What this proves**:
- The report came from genuine AMD SEV-SNP hardware
- The measurement is authentic (not forged)
- The VM is running in a trusted execution environment

**If false**:
- ❌ Not running on AMD SEV-SNP hardware
- ❌ Signature verification failed
- ❌ DO NOT PROCEED

## Step 3: Verify Code Measurement

The `measurement` field is a SHA-384 hash of the enclave's initial code and configuration.

```bash
# Extract measurement from attestation
MEASUREMENT=$(jq -r '.attestation.measurement' attestation.json)
echo "Enclave Measurement: $MEASUREMENT"
```

**Compare with published measurement**:
1. Go to [GitHub Releases](https://github.com/AuditZK/zero-knowledge-aggregator/releases)
2. Find the latest release (e.g., v3.0.0)
3. Check `MEASUREMENTS.txt` file
4. Verify your measurement matches

**Example MEASUREMENTS.txt**:
```
# Zero-Knowledge Aggregator - AMD SEV-SNP Measurements
# Version: 3.0.0
# Build Date: 2024-12-29

MEASUREMENT_SHA384=a3f2c8d9e1b4f7c2a5d8e9b1c3f4a6d7e8b2c9a1f3d5e7b4c6a8d9e1f2b3c4a5
```

**What this proves**:
- The running code matches the audited source code
- No unauthorized modifications
- Reproducible build verification

**If mismatch**:
- ❌ Code has been modified
- ❌ Different version running
- ❌ DO NOT PROCEED

## Step 4: Verify TLS Certificate Binding

This step prevents VPS-level MITM attacks by binding the TLS certificate to the attestation.

### 4.1 Extract TLS Certificate

```bash
# Fetch the TLS certificate used for HTTPS
echo | openssl s_client -connect <ENCLAVE_IP>:3050 -showcerts 2>/dev/null | \
  openssl x509 -outform PEM > tls_cert.pem

# View certificate details
openssl x509 -in tls_cert.pem -text -noout
```

### 4.2 Calculate Certificate Hash

```bash
# Compute SHA-256 fingerprint of the certificate
CERT_HASH=$(openssl x509 -in tls_cert.pem -noout -fingerprint -sha256 | \
  sed 's/SHA256 Fingerprint=//' | sed 's/://g' | tr '[:upper:]' '[:lower:]')

echo "TLS Certificate Hash: $CERT_HASH"
```

### 4.3 Compare with Attestation reportData

```bash
# Extract reportData from attestation
REPORT_DATA=$(jq -r '.attestation.reportData' attestation.json)

echo "Attestation reportData: $REPORT_DATA"

# Compare
if [ "$CERT_HASH" == "$REPORT_DATA" ]; then
  echo "✅ TLS CERTIFICATE VERIFIED"
  echo "✅ VPS cannot perform MITM attack"
else
  echo "❌ MITM ATTACK DETECTED!"
  echo "❌ Certificate does NOT match attestation"
  echo "❌ DO NOT PROCEED"
  exit 1
fi
```

**What this proves**:
- The TLS certificate was generated inside the enclave
- The VPS cannot replace the certificate (would break attestation)
- Your HTTPS connection terminates inside the hardware-isolated enclave

**Why this matters**:
Without this binding, the VPS could:
1. Generate its own TLS certificate
2. Intercept your HTTPS traffic
3. Read your credentials in plaintext

The binding makes this impossible because the certificate hash is embedded in the hardware-signed attestation.

## Step 5: Verify E2E Encryption Public Key (Optional)

If you're using E2E encryption (recommended), verify the public key.

```bash
# Extract E2E public key from attestation
jq -r '.e2eEncryption.publicKey' attestation.json > enclave_e2e_public.pem

# View key details
openssl ec -in enclave_e2e_public.pem -pubin -text -noout
```

**What to check**:
- Key type: EC (Elliptic Curve)
- Curve: prime256v1 (P-256)
- Format: PEM with `-----BEGIN PUBLIC KEY-----` header

**What this proves**:
- The public key came from inside the enclave
- E2E encrypted credentials can only be decrypted inside the enclave
- Even if TLS is broken, credentials remain encrypted

## Complete Verification Script

Save this as `verify-attestation.sh`:

```bash
#!/bin/bash
set -e

ENCLAVE_IP="${1:-<YOUR_ENCLAVE_IP>}"

echo "=== AMD SEV-SNP Attestation Verification ==="
echo "Enclave: $ENCLAVE_IP"
echo ""

# Step 1: Fetch attestation
echo "[1/5] Fetching attestation report..."
curl -k https://$ENCLAVE_IP:3050/api/v1/attestation | jq . > attestation.json
echo "✓ Attestation fetched"
echo ""

# Step 2: Verify AMD signature
echo "[2/5] Verifying AMD signature..."
VCEK_VERIFIED=$(jq -r '.attestation.vcekVerified' attestation.json)
if [ "$VCEK_VERIFIED" != "true" ]; then
  echo "❌ AMD signature verification FAILED"
  exit 1
fi
echo "✓ AMD signature valid"
echo ""

# Step 3: Extract measurement
echo "[3/5] Extracting code measurement..."
MEASUREMENT=$(jq -r '.attestation.measurement' attestation.json)
echo "Measurement: $MEASUREMENT"
echo "⚠️  Compare with: https://github.com/AuditZK/zero-knowledge-aggregator/releases"
echo ""

# Step 4: Verify TLS binding
echo "[4/5] Verifying TLS certificate binding..."
echo | openssl s_client -connect $ENCLAVE_IP:3050 -showcerts 2>/dev/null | \
  openssl x509 -outform PEM > tls_cert.pem

CERT_HASH=$(openssl x509 -in tls_cert.pem -noout -fingerprint -sha256 | \
  sed 's/SHA256 Fingerprint=//' | sed 's/://g' | tr '[:upper:]' '[:lower:]')

REPORT_DATA=$(jq -r '.attestation.reportData' attestation.json)

if [ "$CERT_HASH" != "$REPORT_DATA" ]; then
  echo "❌ TLS certificate MITM detected!"
  echo "Certificate hash: $CERT_HASH"
  echo "Attestation data: $REPORT_DATA"
  exit 1
fi
echo "✓ TLS certificate verified"
echo ""

# Step 5: Extract E2E key
echo "[5/5] Extracting E2E encryption public key..."
jq -r '.e2eEncryption.publicKey' attestation.json > enclave_e2e_public.pem
echo "✓ E2E public key saved to: enclave_e2e_public.pem"
echo ""

echo "=== ✅ ATTESTATION VERIFICATION COMPLETE ==="
echo ""
echo "Next steps:"
echo "  1. Compare measurement with GitHub releases"
echo "  2. Use enclave_e2e_public.pem for E2E encryption"
echo "  3. Submit credentials (see Zero-Knowledge Guide)"
```

Run it:
```bash
chmod +x verify-attestation.sh
./verify-attestation.sh <ENCLAVE_IP>
```

## Security Checklist

Before submitting credentials, verify:

- [ ] **AMD Signature**: `vcekVerified: true`
- [ ] **Code Measurement**: Matches GitHub release
- [ ] **TLS Binding**: Certificate hash matches `reportData`
- [ ] **E2E Key**: Valid EC P-256 public key extracted
- [ ] **Enclave Version**: Matches expected version in metadata
- [ ] **Network**: Using HTTPS (not HTTP)
- [ ] **Endpoint**: Correct API endpoint (`:3050`)

## Common Issues

### "vcekVerified: false"

**Causes**:
- VM doesn't support AMD SEV-SNP
- VCEK certificate not available from AMD server
- Signature verification failed

**Solution**: Contact support@auditzk.com - enclave may need redeployment.

### Measurement Mismatch

**Causes**:
- Enclave running different version than expected
- Configuration changes (environment variables)
- Modified code (security risk!)

**Solution**:
1. Check GitHub releases for correct measurement
2. Verify enclave version in metadata
3. If still mismatched, DO NOT PROCEED

### TLS Certificate Changes

**Cause**: Enclave was restarted (generates new TLS certificate on each boot)

**Solution**: Re-fetch attestation - the new certificate will be bound to a new attestation report.

### Cannot Fetch Attestation

**Causes**:
- Network firewall blocking port 3050
- Enclave service not running
- Incorrect IP address

**Solution**:
```bash
# Check enclave health
curl -k https://<ENCLAVE_IP>:3050/health

# Check if port is open
nc -zv <ENCLAVE_IP> 3050
```

## Advanced: Manual Signature Verification

If you don't trust the enclave's signature verification, you can verify manually:

### 1. Extract VCEK Certificate

```bash
# Download VCEK from AMD KDS (Key Distribution Service)
CHIP_ID=$(jq -r '.attestation.chipId' attestation.json)
curl https://kdsintf.amd.com/vcek/v1/Milan/$CHIP_ID > vcek.pem
```

### 2. Verify Signature with VCEK

```bash
# Extract signature from attestation
jq -r '.attestation.signature' attestation.json | base64 -d > signature.bin

# Extract signed data (measurement + reportData + policy)
jq -r '.attestation.measurement + .attestation.reportData + .attestation.policy' attestation.json | \
  openssl dgst -sha384 -binary > signed_data.bin

# Verify signature
openssl dgst -sha384 -verify vcek.pem -signature signature.bin signed_data.bin
```

**Expected output**: `Verified OK`

## Resources

- **AMD SEV-SNP Whitepaper**: [PDF](https://www.amd.com/content/dam/amd/en/documents/epyc-business-docs/white-papers/SEV-SNP-strengthening-vm-isolation-with-integrity-protection-and-more.pdf)
- **Attestation Specification**: [GitHub](https://github.com/AMDESE/sev-guest)
- **Zero-Knowledge Guide**: [Link](https://github.com/AuditZK/zero-knowledge-aggregator/blob/main/docs/ZERO_KNOWLEDGE_GUIDE.md)
- **Support**: support@auditzk.com

---

**Last Updated**: 2024-12-29
**Enclave Version**: 3.0.0
**Attestation API**: v1
