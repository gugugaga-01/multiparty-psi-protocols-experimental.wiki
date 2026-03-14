# KS05 T-MPSI Protocol

The KS05 protocol implements **threshold multi-party Private Set Intersection** using Paillier threshold encryption. It was introduced by Kissner and Song at CRYPTO 2005 [[doi]](https://doi.org/10.1007/11535218_15).

## How It Works

In threshold MPSI, an element appears in the output only if it is held by at least _t_ out of _n_ parties. The core idea: each party encodes their set as a polynomial whose roots are the set elements. These polynomials are multiplied together homomorphically under Paillier encryption. The product polynomial has roots at exactly the intersection elements. Threshold decryption ensures no single party can decrypt the result alone.

## Protocol Steps

### Step 0: Key Distribution (Setup)

A trusted dealer generates a Paillier key pair (3072-bit modulus) and splits the secret key into _n_ shares using Shamir secret sharing:

- **Public key** `(n, n², g, θ, δ)` — shared with all parties
- **Secret share** `sᵢ` — unique to each party _i_

Each party connects to the dealer via `GetKeyShare` RPC to receive its share. After all parties collect their keys, the dealer wipes all sensitive material and shuts down.

### Step 1: Set Size Negotiation

Parties agree on a uniform set size for padding:

1. Each member sends its local set size to the leader
2. Leader computes `maxSetSize = max(all sizes)`
3. Leader broadcasts `maxSetSize` to all members
4. Parties with fewer elements pad their sets with random values

### Step 2: Polynomial Encoding

Each party encodes its input set as a polynomial:

- For input set `{s₁, s₂, ..., sₖ}`, construct polynomial `P(x) = (x - s₁)(x - s₂)...(x - sₖ)`
- The roots of this polynomial are exactly the set elements
- Coefficients are computed modulo the Paillier modulus _n_
- The leader encrypts its polynomial coefficients: `E(a₀), E(a₁), ..., E(aₖ)`

Members also pre-encrypt zeros (`E(0)`) for later rerandomization — adding `E(0)` to a ciphertext produces a fresh encryption of the same value, ensuring semantic security (IND-CPA).

### Step 3: Ring Aggregation

Parties are arranged in a ring topology: **Leader → P₁ → P₂ → ... → Pₙ₋₁ → Leader**.

The leader sends its encrypted polynomial to the first member. Each member in turn:

1. Receives the encrypted polynomial from the previous party
2. Multiplies it coefficient-by-coefficient with their own plaintext polynomial using Paillier's homomorphic scalar multiplication: `E(aⱼ)^bₖ = E(aⱼ · bₖ)`
3. Adds rerandomization (`E(0)`) to each output coefficient
4. Forwards the result to the next party (coefficients are pipelined as they become ready)

After the ring completes, the leader holds `E(∏ᵢ Pᵢ(x))` — the encrypted product of all parties' polynomials.

### Step 4: Broadcast Aggregated Polynomial

The leader broadcasts the fully aggregated encrypted polynomial to all members. Every party now holds a copy of `E(∏ᵢ Pᵢ(x))`.

### Step 5: Derivative and Blinding

Each member computes two things on their copy of the aggregated polynomial:

**Derivative**: Compute the `(t-1)`-th derivative of the encrypted polynomial. This reduces the degree while preserving the intersection roots. The derivative operation works on encrypted coefficients: coefficient `E(aᵢ)` at position _i_ becomes `E(i · aᵢ)` via homomorphic scalar multiplication.

**Blinding**: Each member constructs a blinded polynomial to prevent the leader from learning evaluations at arbitrary points:

```
Blinded = r(x) · E(P(x)) + f(x) · s(x) · E(P⁽ᵗ⁻¹⁾(x))
```

where `r(x)`, `f(x)`, `s(x)` are random polynomials chosen by the member. The blinding ensures the leader learns nothing beyond the roots of the decrypted polynomial.

Each member sends its blinded polynomial back to the leader.

### Step 6: Sum Blinded Polynomials

The leader sums all received blinded polynomials using Paillier homomorphic addition:

```
E(a) · E(b) = E(a + b) mod n²
```

This produces a single encrypted polynomial whose roots are still the intersection elements.

### Step 7: Threshold Decryption

The leader broadcasts the summed polynomial's coefficients to all members for joint decryption:

1. **Partial decryption**: Each party (including the leader) computes a partial decryption of each coefficient using their secret share: `c^(2·sᵢ) mod n²`
2. **Send shares**: Members send their partial decryptions to the leader
3. **Fuse**: The leader combines all partial decryptions via Lagrange interpolation to recover the plaintext coefficients

This requires all _n_ parties to cooperate — with fewer than _t_ shares, the Lagrange interpolation cannot recover the plaintext.

### Step 8: Intersection Extraction (Leader Only)

The leader evaluates the decrypted polynomial at each of its own input elements using Horner's method:

- If `P(y) = 0 mod n` → element _y_ is in the intersection
- If `P(y) ≠ 0` → element _y_ is not in the intersection

The leader returns the intersection to its client. Members learn nothing.

## Message Exchange Summary

| Step | Direction | Content |
|------|-----------|---------|
| 1 | Members → Leader | Local set sizes |
| 1 | Leader → Members | Negotiated max size |
| 3 | Leader → P₁ → P₂ → ... → Leader | Encrypted polynomial coefficients (ring) |
| 4 | Leader → All Members | Aggregated encrypted polynomial |
| 5 | Members → Leader | Blinded polynomial coefficients |
| 7 | Leader → All Members | Summed polynomial for decryption |
| 7 | Members → Leader | Partial decryptions |

## Homomorphic Operations

| Operation | Formula | Purpose |
|-----------|---------|---------|
| Encryption | `E(m) = gᵐ · rⁿ mod n²` | Encrypt plaintext |
| Addition | `E(m₁) · E(m₂) = E(m₁ + m₂)` | Sum encrypted values |
| Scalar multiply | `E(m)ᵏ = E(k · m)` | Polynomial multiplication |
| Rerandomization | `E(m) · E(0) = E(m)` | Fresh ciphertext (IND-CPA) |
| Partial decryption | `c^(2·sᵢ) mod n²` | Threshold share |
| Fuse decryption | `∏(sharesᵢ)^λᵢ` | Lagrange reconstruction |

## Cryptographic Details

| Parameter | Value |
|-----------|-------|
| **Encryption** | Paillier threshold encryption |
| **Key size** | 3072-bit modulus (128-bit security, NIST SP 800-57) |
| **Key distribution** | Trusted dealer with Shamir secret sharing |
| **Communication** | gRPC bidirectional streaming (mTLS optional) |
| **Threat model** | Semi-honest (honest-but-curious) |

## Dealer Setup

The dealer generates Paillier threshold keys and distributes shares. It only needs to run during startup.

```bash
./psi_dealer --parties 3 --listen 0.0.0.0:53050
```

With mTLS:
```bash
./psi_dealer --parties 3 --listen 0.0.0.0:53050 --certs-dir certs/my_certs
```

The dealer:
- Generates keys when the first party connects
- Distributes individual secret shares via `GetKeyShare` RPC
- Verifies party identity via certificate CN when mTLS is enabled
- Wipes all sensitive material (factorization, shares) after all parties collect their keys
- Shuts down automatically

### Dealer Parameters

| Flag | Required | Description |
|------|----------|-------------|
| `--parties` | Yes | Number of parties expected |
| `--listen` | Yes | Listen address (e.g., `0.0.0.0:53050`) |
| `--certs-dir` | No | Directory with `ca.pem`, `dealer.pem`, `dealer-key.pem` |
| `--config` | No | Config file path |

## Running KS05

Each party must include `--dealer` to fetch keys at startup:

```bash
./psi_party --address 10.0.0.1:53000 \
            --addresses 10.0.0.2:53000,10.0.0.3:53000 \
            --dealer 10.0.0.1:53050 \
            --listen 0.0.0.0:50090
```

Clients specify `protocol="ks05_t_mpsi"`:

```python
with PsiClient("10.0.0.1:50090") as client:
    intersection, status = client.compute_intersection(
        elements=["alice", "bob", "charlie"],
        role="leader",
        leader_address="10.0.0.1:53000",
        num_parties=3,
        threshold=3,
        protocol="ks05_t_mpsi",
    )
```

See [[Running the Protocols]] for a complete step-by-step guide.

## Implementation

The KS05 implementation lives in `service/ks05_t_mpsi/`:

```
ks05_t_mpsi/
├── crypto/
│   ├── paillier.h / paillier.cpp    # Paillier operations
│   └── polynomial.h / polynomial.cpp # Polynomial arithmetic
└── protocol/
    └── t_mpsi.h / t_mpsi.cpp         # TMpsiLeader, TMpsiMember classes
```

### Key Functions (crypto)

- `keyGen()` — Single-party key generation
- `distributedKeyGen()` — Threshold key generation (Shamir secret sharing)
- `enc()` / `dec()` — Standard encryption/decryption
- `partialDec()` — Compute partial decryption with secret share
- `fuseDec()` — Combine partial decryptions to recover plaintext
- `homAdd()` / `homSub()` / `homMul()` — Homomorphic operations
- `rerand()` — Re-randomize ciphertext

### Protocol Classes

- **`TMpsiBase`** — Common state: party count, threshold, keys
- **`TMpsiLeader`** — Orchestrates the protocol, returns intersection
- **`TMpsiMember`** — Participates in computation, learns nothing

## Security Notes

- **Trusted dealer model**: The dealer holds all secret key shares temporarily. It must be trusted not to retain them after distribution. A proper interactive DKG (e.g., Pedersen DKG) would eliminate this trust requirement.
- **Semi-honest adversaries**: Parties are assumed to follow the protocol correctly. A malicious party could deviate and compromise security.
- **RNG independence**: After key distribution, NTL's PRNG is reseeded from `/dev/urandom` so all subsequent cryptographic operations are unpredictable and independent per party.
