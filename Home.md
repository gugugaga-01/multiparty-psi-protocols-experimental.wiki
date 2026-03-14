# Multiparty PSI Protocols

Experimental implementations of multi-party **Private Set Intersection** (PSI) protocols for research and evaluation.

Private Set Intersection allows multiple parties to jointly compute the intersection of their private datasets without revealing any elements outside the intersection. This project implements **threshold** variants where an element appears in the output only if it is held by at least _t_ out of _n_ parties.

## Implemented Protocols

| Protocol | Full Name | Reference | Key Technique |
|----------|-----------|-----------|---------------|
| **KS05 T-MPSI** | Threshold Multi-Party PSI | Kissner & Song, CRYPTO 2005 [[doi]](https://doi.org/10.1007/11535218_15) | Paillier threshold encryption |
| **BEH21 T-MPSI** | Threshold MPSI with Bloom Filters | Bay et al., IEEE TIFS 2021 [[doi]](https://doi.org/10.1109/TIFS.2021.3118879) | Bloom filter optimization |
| **YYH26 TT-MPSI** | Threshold-Transparent MPSI | TBD, NDSS 2026 | OPPRF + KKRT OT + BFV BOLE |

## Project Structure

The repository is organized into two top-level directories:

```
multiparty-psi-protocols-experimental/
├── experiments/          # Academic reference implementations (plaintext TCP)
│   ├── ks05_crypto_t-mpsi/
│   ├── beh21_tifs_t-mpsi/
│   └── yyh26_ndss_tt-mpsi/
└── service/              # gRPC service framework (mTLS, dealer, Python client)
    ├── proto/            # Protobuf definitions
    ├── core/             # Shared transport layer
    ├── ks05_t_mpsi/      # KS05 protocol implementation
    ├── yyh26_tt_mpsi/    # YYH26 TT-MPSI protocol implementation
    ├── psi_service/      # Client-facing gRPC service (psi_party binary)
    ├── dealer/           # Key dealer service (psi_dealer binary)
    ├── clients/python/   # Python client SDK
    ├── demos/            # End-to-end demo scripts
    ├── certs/            # mTLS certificate generation
    └── tests/            # Integration and unit tests
```

- **`experiments/`** — Standalone academic reference implementations that communicate over plaintext TCP. Useful for benchmarking and understanding the protocols in isolation.
- **`service/`** — A gRPC-based service framework that wraps the protocol implementations with mTLS, trusted key distribution, and a Python client SDK. Supports per-request protocol selection.

## Quick Start

```bash
# Build the service
mkdir -p build && cd build
cmake ../service
make -j$(nproc)

# Run the KS05 demo (3-party, localhost)
bash service/demos/ks05_t_mpsi/demo.sh

# Run the YYH26 demo (3-party, localhost)
bash service/demos/yyh26_tt_mpsi/demo.sh
```

See [[Building from Source]] for detailed build instructions and prerequisites.

## Wiki Contents

- [[Architecture]] — System design, components, and data flow
- [[Building from Source]] — Prerequisites, build instructions, and CMake options
- [[KS05 T-MPSI Protocol]] — Paillier-based threshold PSI with trusted dealer
- [[YYH26 TT-MPSI Protocol]] — Threshold-transparent PSI with OPPRF and OT
- [[Running the Protocols]] — Step-by-step guide: dealer, parties, and clients
- [[Python Client]] — Python SDK reference and usage examples
- [[mTLS and Certificates]] — Transport security and certificate setup
- [[Testing]] — Running unit and integration tests
- [[Experiments]] — Academic reference implementations and benchmarking

## Security Model

Both protocols operate under the **semi-honest** (honest-but-curious) threat model: parties follow the protocol correctly but may try to learn extra information from the messages they observe.

See [[mTLS and Certificates]] for transport security details and the [[KS05 T-MPSI Protocol]] / [[YYH26 TT-MPSI Protocol]] pages for protocol-specific security notes.

## Disclaimer

This repository contains experimental implementations for research and evaluation purposes.
