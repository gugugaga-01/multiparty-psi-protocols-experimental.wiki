# Running the Protocols

This page describes the service-layer workflows. Standalone experiment binaries are covered in [[Experiments]].

## Demo Scripts

From the repository root, after building the service:

```bash
bash service/demos/ks05/demo.sh
bash service/demos/beh21/demo.sh
```

Options:

```bash
bash service/demos/ks05/demo.sh --parties 5 --threshold 3
bash service/demos/ks05/demo.sh --tls
bash service/demos/beh21/demo.sh --parties 3 --threshold 2
```

YYH26 requires an opt-in build and the YYH26 experiment binary:

```bash
bash service/demos/yyh26/demo.sh
```

There is no dedicated XZH26 shell demo, but XZH26 is available through the service tests, Python client, and web console when compiled in.

## Protocol Requirements

| Protocol | Protocol ID | Dealer | Threshold | Notes |
|----------|-------------|--------|-----------|-------|
| KS05 | `ks05_t_mpsi` | required | `2 <= t <= n` | variable set sizes supported |
| BEH21 | `beh21_ot_mpsi` | required | `2 <= t <= n` | service/webapp expect equal-size sets for stable runs |
| XZH26 | `xzh26_ec_mpsi` | not used | plain MPSI; use `t = n` | equal-size sets required |
| YYH26 | `yyh26_tt_mpsi` | not used | `2 <= t <= n` | opt-in build; internal TCP via cryptoTools |

## Manual Service Setup

### 1. Start the Dealer

Needed for KS05 and BEH21 only:

```bash
build/service/psi_dealer --parties 3 --listen 127.0.0.1:53050
```

Skip this step for XZH26 and YYH26.

### 2. Start Party Processes

Each data owner runs one party. Example for a 3-party dealer-backed deployment:

```bash
build/service/psi_party \
  --address 127.0.0.1:53000 \
  --addresses 127.0.0.1:53001,127.0.0.1:53002 \
  --dealer 127.0.0.1:53050 \
  --listen 127.0.0.1:53100

build/service/psi_party \
  --address 127.0.0.1:53001 \
  --addresses 127.0.0.1:53000,127.0.0.1:53002 \
  --dealer 127.0.0.1:53050 \
  --listen 127.0.0.1:53101

build/service/psi_party \
  --address 127.0.0.1:53002 \
  --addresses 127.0.0.1:53000,127.0.0.1:53001 \
  --dealer 127.0.0.1:53050 \
  --listen 127.0.0.1:53102
```

For dealerless protocols, omit `--dealer`:

```bash
build/service/psi_party \
  --address 127.0.0.1:53000 \
  --addresses 127.0.0.1:53001,127.0.0.1:53002 \
  --listen 127.0.0.1:53100
```

For YYH26, also set the default protocol at startup:

```bash
build/service/psi_party ... --protocol yyh26_tt_mpsi
```

### 3. Submit Client Requests

All parties must submit matching requests concurrently. The leader receives the result; members receive an empty intersection.

```python
from mpsi_client import PsiClient

leader_address = "127.0.0.1:53002"

with PsiClient("127.0.0.1:53102") as client:
    intersection, status = client.compute_intersection(
        elements=["alice", "bob", "charlie"],
        role="leader",
        leader_address=leader_address,
        num_parties=3,
        threshold=3,
        protocol="ks05_t_mpsi",
        timeout=300,
    )
```

## Config Files

`psi_party` supports simple `key = value` config files:

```ini
address = 127.0.0.1:53000
addresses = 127.0.0.1:53001,127.0.0.1:53002
dealer = 127.0.0.1:53050
listen = 127.0.0.1:53100
protocol = ks05_t_mpsi
tls-mode = insecure
```

Run with:

```bash
build/service/psi_party --config party0.conf
```

Command-line flags override config file values.

## TLS Modes

`psi_party` and `psi_dealer` support:

| Mode | Flag | Meaning |
|------|------|---------|
| insecure | `--tls-mode insecure` | plaintext |
| tls | `--tls-mode tls` | encrypted, no peer verification |
| mtls | `--tls-mode mtls` | mutual TLS with CA verification |

See [[mTLS and Certificates]].

## Web Console

For local interactive runs, use the browser console instead of manual process management:

```bash
cd webapp/frontend && npm install && npm run build && cd ..
pip install -r requirements.txt
bash run.sh
```

Open <http://127.0.0.1:38888> and use Demo mode to auto-start a local cluster.
