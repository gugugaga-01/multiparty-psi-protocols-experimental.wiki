# Experiments

The `experiments/` directory contains standalone academic reference implementations of each protocol. These communicate over plaintext TCP and are useful for benchmarking, understanding the protocols in isolation, and comparing performance.

## Available Experiments

| Directory | Protocol | Reference |
|-----------|----------|-----------|
| `experiments/ks05_crypto_t-mpsi/` | KS05 Threshold MPSI | Kissner & Song, CRYPTO 2005 [[doi]](https://doi.org/10.1007/11535218_15) |
| `experiments/beh21_tifs_t-mpsi/` | BEH21 Threshold MPSI | Bay et al., IEEE TIFS 2021 [[doi]](https://doi.org/10.1109/TIFS.2021.3118879) |
| `experiments/yyh26_ndss_tt-mpsi/` | YYH26 TT-MPSI | TBD, NDSS 2026 |

## KS05 Experiment

Academic reference implementation of the Kissner-Song threshold MPSI protocol.

### Building

```bash
cd experiments/ks05_crypto_t-mpsi
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```

### Running

```bash
# Terminal 1 (Party 0)
./ks05_t_mpsi -partyID 0 -numParties 3 -threshold 3 -senderSize 100 -receiverSize 100

# Terminal 2 (Party 1)
./ks05_t_mpsi -partyID 1 -numParties 3 -threshold 3 -senderSize 100 -receiverSize 100

# Terminal 3 (Party 2)
./ks05_t_mpsi -partyID 2 -numParties 3 -threshold 3 -senderSize 100 -receiverSize 100
```

### Benchmarking

Python benchmark scripts are included:

```bash
cd experiments/ks05_crypto_t-mpsi
python3 run_benchmark.py              # Single benchmark run
python3 run_multiple_benchmarks.py     # Multiple configurations
```

## BEH21 Experiment

Bloom filter optimization variant of threshold MPSI.

### Building

```bash
cd experiments/beh21_tifs_t-mpsi
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```

### Running

Uses the same parameter structure as KS05:

```bash
./beh21_t_mpsi -partyID 0 -numParties 3 -threshold 3 -senderSize 100 -receiverSize 100
```

## YYH26 Experiment

Complete TT-MPSI reference implementation with OPPRF, OT extensions, and BFV-based BOLE.

### Prerequisites

The YYH26 experiment uses git submodules for its dependencies:

| Directory | Contents |
|-----------|----------|
| `upstream/` | osu-crypto/MultipartyPSI (cryptoTools, libOTe, Miracl) |
| `libOLE/` | leodec/ole_wahc (Gazelle, OLE implementation) |
| `libOPRF/` | OPPRF implementation (project's core contribution) |

### Building

```bash
cd experiments/yyh26_ndss_tt-mpsi

# Initialize submodules and build dependencies
bash setup.sh

# Build the project
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```

### Running

```bash
# 5 parties, threshold 2, set size 2^10, party 0
./bin/frontend.exe -n 5 -t 2 -m 10 -p 0
```

### Parameters

| Flag | Description |
|------|-------------|
| `-n` | Number of parties |
| `-t` | Threshold |
| `-m` | Set size exponent (log2) — e.g., `-m 10` means 1024 elements |
| `-p` | Party ID (0-indexed) |

Each party must be started in a separate terminal with the same `-n`, `-t`, and `-m` values.

### Benchmarking

Benchmark scripts are in `experiments/yyh26_ndss_tt-mpsi/tools/`.

## Experiments vs. Service

| Aspect | Experiments | Service |
|--------|-------------|---------|
| **Transport** | Plaintext TCP | gRPC (mTLS optional) |
| **Key distribution** | In-process / hardcoded | Trusted dealer (KS05) or per-session (YYH26) |
| **Client interface** | Command-line parameters | Python SDK via gRPC |
| **Purpose** | Benchmarking, research | Deployable multi-party service |
| **Build** | Independent per experiment | Unified CMake build |

The service framework (`service/`) wraps these protocol implementations with proper transport security and a client API. See [[Architecture]] for how the pieces fit together.
