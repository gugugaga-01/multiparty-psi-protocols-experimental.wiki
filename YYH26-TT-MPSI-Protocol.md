# YYH26 TT-MPSI Protocol

The YYH26 protocol implements **threshold-transparent multi-party Private Set Intersection** (TT-MPSI). It will appear at NDSS 2026.

Unlike KS05, this protocol does not require a trusted dealer — keys are generated per-session. "Threshold-transparent" means the threshold parameter _t_ does not need to be fixed at setup time.

## How It Works

The protocol combines several cryptographic building blocks:

1. **OPPRF (Oblivious Programmable Pseudorandom Function)**: Parties evaluate a PRF on their elements without revealing the inputs
2. **KKRT OT Extensions**: Efficient oblivious transfer using the KKRT protocol for fast base-OT amplification
3. **BFV BOLE (Batch Oblivious Linear Evaluation)**: Homomorphic encryption (BFV scheme) for batched linear operations
4. **Shamir Secret Sharing**: Threshold reconstruction over 4 CRT moduli

## Cryptographic Details

| Parameter | Value |
|-----------|-------|
| **Core primitives** | OPPRF + KKRT OT + BFV homomorphic encryption |
| **Secret sharing** | Shamir over 4 CRT moduli |
| **Security parameter** | 40 bits |
| **Key distribution** | Per-session (no dealer needed) |
| **Client communication** | gRPC (mTLS optional) |
| **Internal crypto transport** | Unencrypted TCP (BtEndpoint) |
| **Threat model** | Semi-honest (honest-but-curious) |

## Running YYH26

No dealer is needed. Start parties without `--dealer`:

```bash
./psi_party --address 10.0.0.1:53000 \
            --addresses 10.0.0.2:53000,10.0.0.3:53000 \
            --listen 0.0.0.0:50090
```

Clients specify `protocol="yyh26_tt_mpsi"`:

```python
with PsiClient("10.0.0.1:50090") as client:
    intersection, status = client.compute_intersection(
        elements=["alice", "bob", "charlie"],
        role="leader",
        leader_address="10.0.0.1:53000",
        num_parties=3,
        threshold=3,
        protocol="yyh26_tt_mpsi",
    )
```

See [[Running the Protocols]] for a complete step-by-step guide.

## Build Requirements

YYH26 is an optional build target. It requires pre-built libraries from the experiments directory:

```bash
# Step 1: Build experiments libraries
cd experiments/yyh26_ndss_tt-mpsi
bash setup.sh
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)

# Step 2: Build service with YYH26 enabled
cd build
cmake ../service -DMPSI_BUILD_YYH26=ON
make -j$(nproc)
```

Additional dependencies: Boost (system, thread), Miracl (pre-built in `upstream/thirdparty/`).

See [[Building from Source]] for full details.

## Implementation

The service-layer implementation lives in `service/yyh26_tt_mpsi/`:

```
yyh26_tt_mpsi/
└── protocol/
    ├── tt_mpsi.h      # TTMpsiLeader, TTMpsiMember, TTMpsiConfig
    └── tt_mpsi.cpp    # Protocol implementation
```

### Configuration

```cpp
struct TTMpsiConfig {
    int numParties;
    int threshold;
    int partyID;
    int tcpBasePort = 1100;                    // Base port for internal crypto channels
    std::map<int, std::string> partyHostnames; // Defaults to "localhost"
};
```

### Internal TCP Port Scheme

Internal crypto phases use direct TCP connections via cryptoTools' `BtEndpoint`. Ports are computed as:

```
port = basePort + min(i, j) * 100 + max(i, j)
```

where `i` and `j` are the two communicating party indices.

## Current Limitations

- **Unencrypted TCP**: Internal crypto channels between parties use unencrypted TCP (ports 11000+). Protocol-level crypto (OT, BFV) protects data confidentiality, but traffic metadata is visible on the wire. Deploy on trusted networks or use external tunneling (e.g., WireGuard, SSH tunnels).
- **Localhost default**: TCP connections currently default to `"localhost"`. Multi-machine deployments require configuring `partyHostnames` in `TTMpsiConfig`.
- **No concurrent sessions**: Each party handles one protocol execution at a time.

## Security Notes

- **No trusted dealer**: Keys are generated per-session, eliminating the single point of trust present in KS05.
- **Semi-honest adversaries**: Like KS05, parties are assumed to follow the protocol correctly.
- **Transport gap**: While the cryptographic protocol protects data confidentiality, the lack of transport encryption on internal channels means traffic metadata (timing, sizes) is visible. This is inherited from the upstream cryptoTools library.

## Upstream Dependencies

The YYH26 implementation depends on several external libraries managed as git submodules:

| Submodule | Contents |
|-----------|----------|
| `upstream/` (osu-crypto/MultipartyPSI) | cryptoTools, libOTe, Miracl |
| `libOLE/` (leodec/ole_wahc) | Gazelle, OLE implementation |

The project's own contribution is `libOPRF/` (OPPRF implementation).
