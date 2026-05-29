# Python Client

The Python SDK lives in `service/clients/python/` and wraps the `PsiService.ComputeIntersection` gRPC API.

## Installation

From the repository root:

```bash
pip install -r webapp/requirements.txt
```

For direct SDK use, the minimum runtime dependencies are `grpcio` and `protobuf`.

Use the local client package by adding it to `PYTHONPATH`:

```bash
export PYTHONPATH="$PWD/service/clients/python:$PYTHONPATH"
```

## Basic Usage

```python
from mpsi_client import PsiClient

with PsiClient("127.0.0.1:53102") as client:
    intersection, status = client.compute_intersection(
        elements=["alice", "bob", "charlie"],
        role="leader",
        leader_address="127.0.0.1:53002",
        protocol="ks05_t_mpsi",
        num_parties=3,
        threshold=3,
        timeout=300,
    )
    print(intersection)
    print(status)
```

The return value is `(intersection, status_message)`. If the service returns a non-OK status, the client raises `RuntimeError` with the service message.

## Constructor

```python
PsiClient(
    target: str,
    *,
    tls: bool = False,
    ca_cert: str | None = None,
    client_cert: str | None = None,
    client_key: str | None = None,
)
```

| Argument | Description |
|----------|-------------|
| `target` | Party client-facing gRPC address, for example `127.0.0.1:53102` |
| `tls` | Use a secure gRPC channel |
| `ca_cert` | CA certificate path for verified TLS/mTLS |
| `client_cert` | Client certificate path for mTLS |
| `client_key` | Client private key path for mTLS |

The client disables HTTP proxy use for gRPC channels.

## `compute_intersection`

```python
compute_intersection(
    elements: list[str],
    *,
    role: str = "member",
    leader_address: str = "",
    protocol: str = "ks05_t_mpsi",
    num_parties: int = 3,
    threshold: int = 3,
    timeout: float | None = None,
) -> tuple[list[str], str]
```

| Argument | Description |
|----------|-------------|
| `elements` | This party's private input elements |
| `role` | `leader` or `member` |
| `leader_address` | Inter-party address of the leader; all parties must agree |
| `protocol` | One of the compiled protocol IDs |
| `num_parties` | Total participating parties |
| `threshold` | Required match threshold; must be between 2 and `num_parties` |
| `timeout` | Optional RPC timeout in seconds |

Only the leader receives the intersection. Members return an empty list with a completion status.

## File Inputs

```python
with PsiClient("127.0.0.1:53102") as client:
    intersection, status = client.compute_intersection_from_file(
        "input.txt",
        role="leader",
        leader_address="127.0.0.1:53002",
        protocol="ks05_t_mpsi",
        num_parties=3,
        threshold=3,
    )
```

`input.txt` is read one non-empty stripped line per element.

## TLS Example

```python
with PsiClient(
    "127.0.0.1:53102",
    tls=True,
    ca_cert="service/certs/test/ca.pem",
    client_cert="service/certs/test/party2.pem",
    client_key="service/certs/test/party2-key.pem",
) as client:
    intersection, status = client.compute_intersection(...)
```
