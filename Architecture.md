# Architecture

## Overview

The service framework wraps PSI protocol implementations in a gRPC layer, providing mTLS transport security, trusted key distribution, and a Python client SDK. A single `psi_party` process can handle multiple protocols per-request without restarting.

## System Components

```
                  ┌─────────────────────────┐
                  │       psi_dealer        │  (optional, KS05 only)
                  │  Paillier key distrib.  │
                  └────────┬────────────────┘
                           │ key shares
         ┌─────────────────┼─────────────────┐
         ▼                 ▼                  ▼
  ┌─────────────┐  ┌─────────────┐   ┌─────────────┐
  │  psi_party  │  │  psi_party  │   │  psi_party  │
  │  Party 0    │  │  Party 1    │   │  Party 2    │
  │  :50090     │  │  :50091     │   │  :50092     │
  └──────┬──────┘  └──────┬──────┘   └──────┬──────┘
         │                │                  │
    Python/gRPC      Python/gRPC        Python/gRPC
     clients          clients            clients
```

### psi_party

The main service binary. Each data owner runs one instance. It exposes two gRPC services:

- **PsiService** (client-facing) — accepts `ComputeIntersection` requests from Python clients. Clients specify their elements, role (leader/member), and which protocol to use.
- **Ks05PartyService** (inter-party) — bidirectional streaming channel for KS05 protocol messages between parties.

For YYH26, internal crypto phases use unencrypted TCP via cryptoTools' BtEndpoint rather than gRPC.

### psi_dealer

A trusted key dealer for the KS05 protocol. It generates Paillier threshold keys and distributes individual secret shares to each party via gRPC (`GetKeyShare` RPC). The dealer:

1. Generates keys on the first party's request
2. Caches shares until all parties have collected theirs
3. Wipes sensitive key material (factorization, all shares) after distribution
4. Shuts down automatically when complete

The dealer is **not needed** for the YYH26 protocol, which generates keys per-session.

## Transport Layer

### Channel Abstraction

The `core/transport/` module defines an abstract `Channel` interface:

```cpp
class Channel {
    void sendBytes(const std::string& data);
    std::string recvBytes();
    void sendU64(uint64_t val);
    uint64_t recvU64();
};
```

Two implementations:
- **GrpcServerChannel** — wraps a gRPC `ServerReaderWriter` stream (server side of `ProtocolChannel`)
- **GrpcClientChannel** — wraps a gRPC `ClientReaderWriter` stream (client side)

Both include thread-safe read/write mutexes for concurrent access.

### Address Resolution

Parties are identified by their inter-party addresses. All addresses (self + others) are merged and sorted lexicographically to assign consistent indices across all parties. Party 0 (lowest address) acts as the leader when designated.

## Protocol Flow

### KS05 T-MPSI

1. **Key Distribution**: All parties connect to the dealer and receive Paillier public key + individual secret share
2. **Client Submission**: Each party's client sends elements via `ComputeIntersection` RPC
3. **Protocol Execution**: Leader orchestrates multi-round Paillier-based computation over gRPC channels
4. **Result**: Leader returns the intersection to its client; members return empty lists

### YYH26 TT-MPSI

1. **Client Submission**: Each party's client sends elements via `ComputeIntersection` RPC
2. **Session Setup**: Parties establish TCP connections for crypto phases (ports 11000+)
3. **Protocol Execution**: OPPRF, OT extension, BFV BOLE, and Shamir secret sharing phases
4. **Result**: Leader returns the intersection; members return empty lists

## Protobuf Services

| Proto File | Service | RPCs |
|------------|---------|------|
| `psi_service.proto` | `PsiService` | `ComputeIntersection(ComputeRequest) → ComputeResponse` |
| `ks05_party.proto` | `Ks05PartyService` | `ProtocolChannel(stream ChannelMessage) → stream ChannelMessage` |
| `dealer.proto` | `KeyDealer` | `GetKeyShare(KeyShareRequest) → KeyShareResponse` |

### Key Messages

- **ComputeRequest**: `protocol`, `num_parties`, `threshold`, `elements[]`, `role`, `leader_address`
- **ComputeResponse**: `intersection[]`, `status`
- **ChannelMessage**: `oneof { data (bytes), value (uint64) }`
- **KeyShareRequest/Response**: Party index, Paillier public key components (`n`, `theta`, `delta`), secret share

## Build Targets

| Target | Type | Description |
|--------|------|-------------|
| `mpsi_proto` | Library | Generated protobuf/gRPC code |
| `mpsi_core` | Interface lib | Header-only transport layer |
| `ks05_crypto` | Library | Paillier encryption, polynomial operations |
| `ks05_protocol` | Library | KS05 T-MPSI protocol logic |
| `yyh26_protocol` | Library | YYH26 TT-MPSI protocol (optional, `-DMPSI_BUILD_YYH26=ON`) |
| `psi_party` | Executable | Client-facing + inter-party service |
| `psi_dealer` | Executable | Trusted key dealer |
