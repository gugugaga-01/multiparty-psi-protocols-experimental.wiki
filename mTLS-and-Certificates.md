# mTLS and Certificates

The service supports three transport modes for gRPC channels:

| Mode | Flag | Description |
|------|------|-------------|
| `insecure` | `--tls-mode insecure` | plaintext gRPC |
| `tls` | `--tls-mode tls` | encrypted channel without peer certificate verification |
| `mtls` | `--tls-mode mtls` | mutual TLS with certificate verification |

When certificates are provided and no mode is specified, `psi_party` and `psi_dealer` default to `mtls`.

## Generate Test Certificates

```bash
bash service/certs/gen_certs.sh 3 service/certs/test
```

Generated files:

```text
service/certs/test/
├── ca.pem
├── ca-key.pem
├── dealer.pem
├── dealer-key.pem
├── party0.pem
├── party0-key.pem
├── party1.pem
├── party1-key.pem
├── party2.pem
└── party2-key.pem
```

The generated certificates include SANs for localhost use.

## Start Dealer with mTLS

```bash
build/service/psi_dealer \
  --parties 3 \
  --listen 127.0.0.1:53050 \
  --certs-dir service/certs/test \
  --tls-mode mtls
```

## Start Parties with mTLS

```bash
build/service/psi_party \
  --address 127.0.0.1:53000 \
  --addresses 127.0.0.1:53001,127.0.0.1:53002 \
  --dealer 127.0.0.1:53050 \
  --listen 127.0.0.1:53100 \
  --certs-dir service/certs/test \
  --tls-mode mtls
```

`--certs-dir` maps the party's sorted address index to `partyN.pem` and `partyN-key.pem`.

## Explicit Cert Paths

Instead of `--certs-dir`, pass explicit PEM files:

```bash
build/service/psi_party \
  --address 127.0.0.1:53000 \
  --addresses 127.0.0.1:53001,127.0.0.1:53002 \
  --listen 127.0.0.1:53100 \
  --cert service/certs/test/party0.pem \
  --key service/certs/test/party0-key.pem \
  --ca service/certs/test/ca.pem \
  --tls-mode mtls
```

## Python Client with mTLS

```python
from mpsi_client import PsiClient

with PsiClient(
    "127.0.0.1:53102",
    tls=True,
    ca_cert="service/certs/test/ca.pem",
    client_cert="service/certs/test/party2.pem",
    client_key="service/certs/test/party2-key.pem",
) as client:
    intersection, status = client.compute_intersection(...)
```

## TLS-Only Mode

`tls` mode encrypts traffic but disables certificate verification. This is useful for quick local or container testing, but it does not authenticate peers:

```bash
build/service/psi_party ... --cert party.pem --key party-key.pem --tls-mode tls
```

## Docker Defaults

The Docker entrypoint checks `/app/certs`:

- If mounted certificates exist, it injects `--certs-dir /app/certs` and defaults to `mtls`.
- If no certificates exist, it generates a self-signed certificate and defaults to `tls`.

Use `--tls-mode insecure` only for local testing.

## Limitations

YYH26 internal crypto phases use cryptoTools TCP channels rather than the service gRPC transport. Those internal channels are not covered by service mTLS, although protocol-level cryptography still protects plaintext inputs. Traffic metadata remains visible.
