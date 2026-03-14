# Running the Protocols

This guide walks through running a multi-party PSI computation end-to-end.

## Quick Start (Demo Scripts)

The fastest way to try things out:

```bash
# KS05: 3-party threshold PSI with dealer
bash service/demos/ks05_t_mpsi/demo.sh

# KS05: with mTLS
bash service/demos/ks05_t_mpsi/demo.sh --tls

# KS05: custom party count and threshold
bash service/demos/ks05_t_mpsi/demo.sh --parties 5 --threshold 3

# YYH26: 3-party without dealer
bash service/demos/yyh26_tt_mpsi/demo.sh
```

The demos spawn all processes locally, submit test data with known overlap, and verify the intersection result.

## Manual Setup

### Step 1: Start the Dealer (KS05 only)

The dealer distributes Paillier threshold keys. Skip this for YYH26.

```bash
./psi_dealer --parties 3 --listen 0.0.0.0:53050
```

The dealer generates keys when the first party connects and shuts down after all parties have received their shares.

### Step 2: Start Party Processes

Each data owner runs one `psi_party` process. Key flags:

- `--address` — this party's inter-party address (used for protocol communication)
- `--addresses` — other parties' inter-party addresses (comma-separated)
- `--listen` — client-facing port (where Python clients connect)
- `--dealer` — dealer address (required for KS05, omit for YYH26)

```bash
# Party 0
./psi_party --address 127.0.0.1:53000 \
            --addresses 127.0.0.1:53001,127.0.0.1:53002 \
            --dealer 127.0.0.1:53050 \
            --listen 0.0.0.0:50090

# Party 1
./psi_party --address 127.0.0.1:53001 \
            --addresses 127.0.0.1:53000,127.0.0.1:53002 \
            --dealer 127.0.0.1:53050 \
            --listen 0.0.0.0:50091

# Party 2
./psi_party --address 127.0.0.1:53002 \
            --addresses 127.0.0.1:53000,127.0.0.1:53001 \
            --dealer 127.0.0.1:53050 \
            --listen 0.0.0.0:50092
```

Addresses are merged and sorted internally for consistent party index assignment across all parties.

#### Using Config Files

Instead of command-line flags, you can use a config file:

```ini
# party0.conf
address = 127.0.0.1:53000
addresses = 127.0.0.1:53001,127.0.0.1:53002
dealer = 127.0.0.1:53050
listen = 0.0.0.0:50090
```

```bash
./psi_party --config party0.conf
```

Command-line flags override config file values.

### Step 3: Submit Data (Python Client)

Install dependencies:

```bash
pip install grpcio grpcio-tools
```

Each client connects to their party's client-facing port. All parties must submit **concurrently** — the protocol blocks until all parties are ready.

```python
from mpsi_client import PsiClient

# Leader — receives the intersection result
with PsiClient("127.0.0.1:50090") as client:
    intersection, status = client.compute_intersection(
        elements=["alice", "bob", "charlie", "dave"],
        role="leader",
        leader_address="127.0.0.1:53000",
        num_parties=3,
        threshold=3,
        protocol="ks05_t_mpsi",
    )
    print(f"Intersection: {intersection}")

# Member — learns nothing (empty result)
with PsiClient("127.0.0.1:50091") as client:
    intersection, status = client.compute_intersection(
        elements=["alice", "bob", "eve"],
        role="member",
        leader_address="127.0.0.1:53000",
        num_parties=3,
        threshold=3,
        protocol="ks05_t_mpsi",
    )
```

Only the **leader** receives the intersection. Members get an empty list.

### Loading Elements from File

```python
with PsiClient("127.0.0.1:50090") as client:
    intersection, status = client.compute_intersection_from_file(
        "my_data.txt",  # One element per line
        role="leader",
        leader_address="127.0.0.1:53000",
        num_parties=3,
        threshold=3,
    )
```

## Roles

- **Leader**: Orchestrates the protocol and receives the intersection result. Any party can be the leader — it's chosen per-request by the clients.
- **Member**: Participates in the protocol but learns nothing about the result.

The leader is identified by its inter-party address (`leader_address`). All clients in a single computation must specify the same leader.

## Multi-Machine Deployment

For deployment across multiple machines, use actual IP addresses or hostnames:

```bash
# Machine A (10.0.0.1)
./psi_party --address 10.0.0.1:53000 \
            --addresses 10.0.0.2:53000,10.0.0.3:53000 \
            --dealer 10.0.0.1:53050 \
            --listen 0.0.0.0:50090

# Machine B (10.0.0.2)
./psi_party --address 10.0.0.2:53000 \
            --addresses 10.0.0.1:53000,10.0.0.3:53000 \
            --dealer 10.0.0.1:53050 \
            --listen 0.0.0.0:50090
```

> **Note**: YYH26 internal crypto channels currently default to `"localhost"` for TCP connections. Multi-machine YYH26 deployments require configurable hostnames (tracked as future work). KS05 works across machines out of the box.

## Adding mTLS

See [[mTLS and Certificates]] for securing all communication with mutual TLS.

## Parameter Reference

### psi_party

| Flag | Required | Description |
|------|----------|-------------|
| `--address` | Yes | This party's inter-party address |
| `--addresses` | Yes | Other parties' addresses (comma-separated) |
| `--dealer` | No | Dealer address (required for KS05) |
| `--listen` | No | Client-facing listen address (default: `0.0.0.0:50090`) |
| `--protocol` | No | Default protocol (default: `ks05_t_mpsi`); clients can override per-request |
| `--certs-dir` | No | mTLS certificate directory |
| `--config` | No | Config file path |

### psi_dealer

| Flag | Required | Description |
|------|----------|-------------|
| `--parties` | Yes | Number of parties expected |
| `--listen` | Yes | Listen address |
| `--certs-dir` | No | mTLS certificate directory |
| `--config` | No | Config file path |
