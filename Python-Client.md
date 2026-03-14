# Python Client

The Python client SDK provides a simple interface for submitting elements and retrieving PSI results.

## Installation

```bash
pip install grpcio grpcio-tools
```

The client module is located at `service/clients/python/`. The generated protobuf stubs are included in `service/clients/python/generated/`.

## Basic Usage

```python
from mpsi_client import PsiClient

# Connect to a party's client-facing port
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
    print(f"Status: {status.code} - {status.message}")
```

## API Reference

### PsiClient

```python
PsiClient(address, tls=False, ca_cert=None, client_cert=None, client_key=None)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `address` | str | (required) | Party's client-facing address (e.g., `"127.0.0.1:50090"`) |
| `tls` | bool | `False` | Enable TLS/mTLS |
| `ca_cert` | str | `None` | Path to CA certificate file |
| `client_cert` | str | `None` | Path to client certificate (for mTLS) |
| `client_key` | str | `None` | Path to client private key (for mTLS) |

The client automatically disables HTTP proxy (`GRPC_ARG_ENABLE_HTTP_PROXY=0`) to avoid issues with system proxy settings.

Supports context manager protocol (`with` statement).

### compute_intersection()

```python
client.compute_intersection(
    elements,
    role="member",
    leader_address="",
    num_parties=3,
    threshold=3,
    protocol="ks05_t_mpsi",
    timeout=None,
)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `elements` | list[str] | (required) | Input set elements |
| `role` | str | `"member"` | `"leader"` or `"member"` |
| `leader_address` | str | `""` | Inter-party address of the leader |
| `num_parties` | int | `3` | Total number of participating parties |
| `threshold` | int | `3` | Minimum parties holding an element for it to appear in result |
| `protocol` | str | `"ks05_t_mpsi"` | Protocol: `"ks05_t_mpsi"` or `"yyh26_tt_mpsi"` |
| `timeout` | float | `None` | RPC timeout in seconds |

**Returns**: `(intersection, status)` tuple
- `intersection`: list of strings (non-empty only for leader)
- `status`: object with `.code` and `.message` fields

### compute_intersection_from_file()

```python
client.compute_intersection_from_file(
    filepath,
    role="member",
    leader_address="",
    num_parties=3,
    threshold=3,
    protocol="ks05_t_mpsi",
    timeout=None,
)
```

Reads elements from a file (one per line) and calls `compute_intersection()`.

## Examples

### KS05 with 3 Parties

```python
import threading
from mpsi_client import PsiClient

def run_member(address, elements):
    with PsiClient(address) as client:
        client.compute_intersection(
            elements=elements,
            role="member",
            leader_address="127.0.0.1:53000",
            num_parties=3,
            threshold=3,
            protocol="ks05_t_mpsi",
        )

# Members in background threads
t1 = threading.Thread(target=run_member, args=("127.0.0.1:50091", ["alice", "bob", "eve"]))
t2 = threading.Thread(target=run_member, args=("127.0.0.1:50092", ["alice", "bob", "frank"]))
t1.start()
t2.start()

# Leader in main thread
with PsiClient("127.0.0.1:50090") as client:
    intersection, status = client.compute_intersection(
        elements=["alice", "bob", "charlie"],
        role="leader",
        leader_address="127.0.0.1:53000",
        num_parties=3,
        threshold=3,
        protocol="ks05_t_mpsi",
    )
    print(f"Intersection: {intersection}")  # ["alice", "bob"]

t1.join()
t2.join()
```

### With mTLS

```python
with PsiClient("127.0.0.1:50090",
               tls=True,
               ca_cert="certs/ca.pem",
               client_cert="certs/party0.pem",
               client_key="certs/party0-key.pem") as client:
    intersection, status = client.compute_intersection(
        elements=["alice", "bob", "charlie"],
        role="leader",
        leader_address="127.0.0.1:53000",
        num_parties=3,
        threshold=3,
    )
```

### YYH26 Protocol

```python
with PsiClient("127.0.0.1:50090") as client:
    intersection, status = client.compute_intersection(
        elements=["alice", "bob", "charlie"],
        role="leader",
        leader_address="127.0.0.1:53000",
        num_parties=3,
        threshold=3,
        protocol="yyh26_tt_mpsi",
    )
```

## Important Notes

- All parties must submit **concurrently** — the protocol blocks until all parties are ready
- Only the **leader** receives the intersection; members always get an empty list
- The `leader_address` must be the same across all clients in a single computation
- Any party can be the leader — it's chosen per-request
