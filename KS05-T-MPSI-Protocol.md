# KS05 T-MPSI Protocol

The KS05 protocol implements **threshold multi-party Private Set Intersection** using Paillier threshold encryption. It was introduced by Kissner and Song at CRYPTO 2005 [[doi]](https://doi.org/10.1007/11535218_15).

## How It Works

In threshold MPSI, an element appears in the output only if it is held by at least _t_ out of _n_ parties. The protocol works as follows:

1. **Key Distribution**: A trusted dealer generates a Paillier key pair and splits the secret key into _n_ shares using Shamir secret sharing. Each party receives the public key and their individual share.
2. **Polynomial Encoding**: Each party encodes their set as a polynomial whose roots are the set elements. The polynomial coefficients are encrypted under the Paillier public key.
3. **Homomorphic Computation**: The leader collects encrypted polynomials and combines them homomorphically. The combined polynomial has roots at exactly the elements appearing in >= _t_ parties' sets.
4. **Threshold Decryption**: Each party produces a partial decryption using their secret key share. The leader fuses the partial decryptions to recover the result.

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
