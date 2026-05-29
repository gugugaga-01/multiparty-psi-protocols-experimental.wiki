# Architecture

## Overview

The repository has three layers:

- `experiments/`: standalone research implementations and benchmark tooling.
- `service/`: gRPC service framework with protocol plugins, mTLS, dealer support, tests, and Python clients.
- `webapp/`: browser console that drives the service binaries and Python SDK.

The service layer is the primary runtime. Each data owner runs a `psi_party` process. Dealer-backed protocols also use a `psi_dealer` process for Paillier threshold key distribution.

## Service Topology

```text
                  +-------------------------+
                  |       psi_dealer        |  KS05/BEH21 only
                  |  Paillier key shares    |
                  +-----------+-------------+
                              |
          +-------------------+-------------------+
          |                   |                   |
          v                   v                   v
  +---------------+   +---------------+   +---------------+
  |   psi_party   |   |   psi_party   |   |   psi_party   |
  |   Party 0     |   |   Party 1     |   |   Party 2     |
  | client gRPC   |   | client gRPC   |   | client gRPC   |
  | inter-party   |   | inter-party   |   | inter-party   |
  +-------+-------+   +-------+-------+   +-------+-------+
          ^                   ^                   ^
          |                   |                   |
      Python client       Python client       Python client
      or webapp           or webapp           or webapp
```

## Main Binaries

### `psi_party`

`psi_party` exposes the client-facing `PsiService` RPC. Clients call `ComputeIntersection` with:

- protocol ID
- party count
- threshold
- input elements
- role (`leader` or `member`)
- leader inter-party address

At startup, `psi_party` builds its `PartyConfig`, configures TLS, initializes all compiled protocol plugins, and serves requests.

### `psi_dealer`

`psi_dealer` is used by KS05 and BEH21. It generates Paillier threshold keys, serves one secret share per party, waits for all parties to collect, allows a short grace period for late fetches, then shuts down.

The dealer temporarily holds sensitive key material and must run in a trusted environment.

## Protocol Registry

Service protocols implement `mpsi::PsiProtocol` in `service/core/protocol.h` and self-register through `REGISTER_PROTOCOL`.

A single `psi_party` binary can support several compiled protocols. `PsiServiceImpl` selects the protocol per request by string ID:

```text
ks05_t_mpsi
beh21_ot_mpsi
xzh26_ec_mpsi
yyh26_tt_mpsi
```

If a requested protocol was not compiled in, the response status is `STATUS_INVALID_PARAMS` and includes the available protocol list.

## Transport

The core transport abstraction is `mpsi::Channel`:

```cpp
void sendBytes(const std::string& data);
std::string recvBytes();
void sendU64(uint64_t value);
uint64_t recvU64();
```

Implementations include:

- `GrpcServerChannel`: wraps server-side bidirectional gRPC streams.
- `GrpcClientChannel`: wraps client-side bidirectional gRPC streams.
- `InProcessChannel`: used by tests.

KS05, BEH21, and XZH26 service plugins use the gRPC channel wrapper for inter-party protocol traffic. YYH26 delegates internal crypto phases to its upstream cryptoTools TCP networking.

## Address and Party IDs

Each party is configured with:

- `--address`: this party's inter-party address.
- `--addresses`: comma-separated addresses for every other party.

Every party merges self plus others and sorts lexicographically. The sorted index becomes `party_id`, so all parties must use identical address strings for consistent indexing.

The leader is chosen per request through `leader_address`. All clients in one computation must provide the same leader address.

## Webapp Layer

The web console is a thin orchestration layer:

- `webapp/server.py`: HTTP static/API server.
- `webapp/cluster.py`: starts and stops local `psi_dealer`/`psi_party` subprocesses.
- `webapp/frontend/`: React/Vite UI.

The webapp scans the compiled `psi_party` binary for known protocol ID strings and only shows protocols that are actually available.

## Build-Time Constraints

XZH26 and YYH26 cannot both be linked into one `psi_party`; both vendor conflicting osuCrypto/cryptoTools symbols. The default build enables XZH26 and disables YYH26. Build YYH26 with:

```bash
cmake .. -DMPSI_BUILD_YYH26=ON -DMPSI_BUILD_XZH26=OFF
```
