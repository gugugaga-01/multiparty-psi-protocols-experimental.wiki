# YYH26 TT-MPSI Protocol

The YYH26 protocol implements **threshold-transparent multi-party Private Set Intersection** (TT-MPSI). It will appear at NDSS 2026.

Unlike KS05, this protocol does not require a trusted dealer — keys are generated per-session. "Threshold-transparent" means the threshold parameter _t_ does not need to be fixed at setup time.

## How It Works

The protocol combines several cryptographic building blocks:

- **OPPRF (Oblivious Programmable Pseudorandom Function)**: Allows the sender to program a PRF such that the receiver learns the PRF output only for elements in their own set, without revealing which elements they queried. Built on KKRT N-Choose-One OT.
- **KKRT OT Extensions**: Efficient oblivious transfer protocol for fast base-OT amplification, used as the underlying primitive for OPPRF.
- **BFV BOLE (Batch Oblivious Linear Evaluation)**: Homomorphic encryption (BFV scheme) enabling a receiver with input _x_ to learn `a·x + b` without the sender learning _x_, and without the receiver learning _a_ or _b_ individually.
- **Shamir Secret Sharing**: Threshold reconstruction over 4 CRT moduli (32-bit primes). A secret is split into _n_ shares such that any _t_ shares can reconstruct it, but fewer than _t_ reveal nothing.
- **CRT Packing**: Arithmetic is performed modulo 4 independent 32-bit primes, then combined into 128-bit values via the Chinese Remainder Theorem.

## Protocol Steps

The protocol has four sequential phases. The leader (party _n-1_) orchestrates; members participate but learn nothing about the result.

### Phase 1: Secret Sharing via OPPRF (Leader → Members)

The leader creates Shamir secret shares of each input element and distributes them to members via OPPRF.

1. **Hashing**: All parties hash their input elements into bins using cuckoo hashing (cuckoo bins for primary placement, simple bins for overflow)
2. **Share generation**: For each input element _e_ and each CRT modulus _m_, the leader:
   - Constructs a random degree-(_t-1_) Shamir polynomial: `f(x) = e + a₁x + a₂x² + ... + aₜ₋₁xᵗ⁻¹`
   - Evaluates at points 1, 2, ..., _n_ to produce _n_ shares
   - Keeps the share at point _n_ (leader's own share)
3. **OPPRF distribution**: For each of the 4 CRT moduli, the leader runs OPPRF with each member:
   - Leader acts as **OPPRF sender**: programs the PRF with shares corresponding to each element
   - Member acts as **OPPRF receiver**: queries with their own elements and learns only the shares for elements they hold
   - Underlying mechanism: KKRT OT base exchange → OPPRF table encoding → share retrieval

**Result**: Each member learns one share per element (at their evaluation point). The leader holds all _n_ shares for each element.

### Phase 2: Update Values via BOLE (All Parties)

Members generate random "zero-sharing" polynomials and use BOLE to securely update the leader's shares. This step adds randomness that prevents the leader from correlating shares across parties.

1. **Zero-sharing**: Each member, for each CRT modulus _m_:
   - Creates a random polynomial `g(x) = 0 + b₁x + ... + bₜ₋₁xᵗ⁻¹` (constant term is zero)
   - Evaluates at points 1, ..., _n_ to create update values
   - Sends the leader's update value (evaluation at point _n_) directly
2. **Leader aggregation**: The leader adds all received update values to its own shares: `leaderShare += Σ updates`
3. **BOLE rounds**: For all party pairs:
   - **Leader ↔ Member**: Leader acts as BOLE receiver, member as sender. The BOLE computes `c = a·x + b` homomorphically, where _a_ and _b_ encode the member's random values
   - **Member ↔ Member**: All member pairs run BOLEs to exchange update information for cross-party consistency

**Result**: The leader has updated shares that incorporate randomness from all members. The zero-sharing polynomials ensure that reconstructing the original secret requires exactly _t_ parties.

### Phase 3: Reconstruction via OPPRF (Members → Leader)

Roles reverse — members send their updated shares back to the leader via OPPRF.

1. **Share return**: For each of the 4 CRT moduli:
   - Members act as **OPPRF senders**, encoding their updated shares (original share + BOLE results)
   - Leader acts as **OPPRF receiver**, retrieving final shares for elements in its set
2. **Index mapping**: A 5th OPPRF round maps OLE indices to elements, allowing the leader to correctly associate values
3. **CRT assembly**: The leader combines 4 × 32-bit CRT shares into 128-bit combined values for each party and each element

**Result**: The leader holds `endShares[party][element]` — final shares from all _n_ parties for each element.

### Phase 4: Threshold-Transparent Intersection (Leader Only)

The leader performs Shamir reconstruction to find intersection elements. This is the "threshold-transparent" step:

1. **Generate all valid subsets**: Enumerate all C(_n-1_, _t-1_) combinations of member indices. The leader (party _n-1_) is always included, so each subset has exactly _t_ parties.
2. **For each element _e_** in the leader's set:
   - For each combination of _t_ parties:
     - Collect the _t_ shares from `endShares`
     - Perform Lagrange interpolation at _x = 0_ across all 4 CRT moduli:
       ```
       L_i(0) = ∏_{j≠i} (-x_j) / (x_i - x_j)
       secret = Σ_i L_i(0) · share_i  (mod each CRT prime)
       ```
     - Check if the reconstructed secret matches the original element _e_ across all 4 moduli
     - If **yes**: element is in the intersection (stop trying other combinations)
     - If **no**: try the next combination
3. **Return**: Elements that successfully reconstruct under any valid _t_-subset

**Why "threshold-transparent"**: The protocol does not require parties to agree in advance on _which_ subset of _t_ parties will contribute. The leader simply tries all possible valid subsets and checks which ones reconstruct the original secret. This makes the threshold parameter transparent to the parties during execution.

## Communication Pattern Summary

| Phase | Direction | Method | Content |
|-------|-----------|--------|---------|
| 1 | Leader → Each Member | 4× OPPRF | Shamir shares (one per CRT modulus) |
| 2 | Members → Leader | Direct TCP | Zero-sharing update values |
| 2 | Leader ↔ Members | BOLE | Homomorphic linear evaluations |
| 2 | Member ↔ Member | BOLE | Cross-party update exchanges |
| 3 | Each Member → Leader | 5× OPPRF | Updated shares + index mapping |
| 4 | Leader only | Local | Lagrange reconstruction |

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
