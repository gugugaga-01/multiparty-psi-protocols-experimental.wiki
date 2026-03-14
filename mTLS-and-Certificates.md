# mTLS and Certificates

When TLS is enabled, **all** gRPC communication — inter-party, dealer, and client-facing — uses mutual TLS (mTLS). Both sides present certificates, and the server verifies the client's identity.

## Generating Certificates

The included script creates a self-signed CA and per-party/dealer certificates:

```bash
bash service/certs/gen_certs.sh <num_parties> <output_dir>
```

Example for 3 parties:

```bash
bash service/certs/gen_certs.sh 3 certs/my_certs
```

### Generated Files

```
certs/my_certs/
├── ca.pem              # Certificate Authority certificate
├── ca-key.pem          # CA private key
├── party0.pem          # Party 0 certificate (CN=party0)
├── party0-key.pem      # Party 0 private key
├── party1.pem          # Party 1 certificate (CN=party1)
├── party1-key.pem      # Party 1 private key
├── party2.pem          # Party 2 certificate (CN=party2)
├── party2-key.pem      # Party 2 private key
├── dealer.pem          # Dealer certificate (CN=dealer)
└── dealer-key.pem      # Dealer private key
```

### Certificate Details

| Property | Value |
|----------|-------|
| **Key type** | RSA-3072 (128-bit security) |
| **Validity** | 365 days |
| **Party CN** | `party0`, `party1`, `party2`, ... |
| **Dealer CN** | `dealer` |
| **SANs** | `localhost`, `party{i}` (or `dealer`), `127.0.0.1` |

The SANs include `localhost` and `127.0.0.1`, so certificates work out of the box on a single machine.

## CN-to-Index Mapping

Certificate Common Names must match party indices derived from sorted address order:

1. All inter-party addresses (self + others) are collected and sorted lexicographically
2. Each party's position in the sorted list determines its index
3. The certificate CN must be `party{index}` (e.g., `party0`, `party1`, ...)

The dealer's CN must always be `dealer`.

## Starting Services with mTLS

### Dealer

```bash
./psi_dealer --parties 3 \
             --listen 0.0.0.0:53050 \
             --certs-dir certs/my_certs
```

### Parties

```bash
./psi_party --address 10.0.0.1:53000 \
            --addresses 10.0.0.2:53000,10.0.0.3:53000 \
            --dealer 10.0.0.1:53050 \
            --listen 0.0.0.0:50090 \
            --certs-dir certs/my_certs
```

### Python Client

```python
with PsiClient("10.0.0.1:50090",
               tls=True,
               ca_cert="certs/my_certs/ca.pem",
               client_cert="certs/my_certs/party0.pem",
               client_key="certs/my_certs/party0-key.pem") as client:
    intersection, status = client.compute_intersection(
        elements=["alice", "bob", "charlie"],
        role="leader",
        leader_address="10.0.0.1:53000",
        num_parties=3,
        threshold=3,
    )
```

## What mTLS Protects

| Communication Path | Without mTLS | With mTLS |
|--------------------|-------------|-----------|
| Client → Party | Plaintext gRPC | Encrypted + authenticated |
| Party ↔ Party (KS05) | Plaintext gRPC | Encrypted + authenticated |
| Party → Dealer | Plaintext gRPC | Encrypted + authenticated |
| Party ↔ Party (YYH26 internal) | Unencrypted TCP | **Still unencrypted TCP** |

> **Note**: YYH26's internal crypto channels (BtEndpoint TCP) are **not** covered by mTLS. These channels use protocol-level crypto (OT, BFV) for data confidentiality, but traffic metadata remains visible. See [[YYH26 TT-MPSI Protocol]] for details.

## Multi-Machine Deployments

For deployments across multiple machines, edit `gen_certs.sh` to add appropriate hostnames or IP addresses as Subject Alternative Names. The default SANs (`localhost`, `127.0.0.1`) only work for single-machine setups.

## CN Verification Behavior

When mTLS is enabled:

- **Dealer**: Verifies that each connecting party's certificate CN matches the expected `party{i}` format
- **Inter-party servers**: Verify peer certificate CN against the party's expected index
- **Client-facing ports**: Use the same TLS configuration as inter-party ports (controlled by `--certs-dir`)

gRPC's `GRPC_SSL_REQUEST_AND_REQUIRE_CLIENT_CERTIFICATE_AND_VERIFY` policy is used — connections without valid client certificates are rejected.
