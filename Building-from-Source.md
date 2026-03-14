# Building from Source

## Prerequisites

### System Libraries

| Library | Purpose | Install (Ubuntu/Debian) |
|---------|---------|------------------------|
| NTL | Number theory (Paillier) | `sudo apt install libntl-dev` |
| GMP | Arbitrary precision arithmetic | `sudo apt install libgmp-dev` |
| gRPC | RPC framework | See [gRPC C++ quickstart](https://grpc.io/docs/languages/cpp/quickstart/) |
| Protobuf | Serialization | Installed with gRPC |

### Compiler

A C++20 capable compiler is required (GCC 10+, Clang 12+).

### Additional YYH26 Prerequisites

If building with YYH26 TT-MPSI support:

| Library | Purpose | Install (Ubuntu/Debian) |
|---------|---------|------------------------|
| Boost (system, thread) | Async I/O for cryptoTools | `sudo apt install libboost-system-dev libboost-thread-dev` |
| Miracl | Elliptic curve crypto | Pre-built in `upstream/thirdparty/` |

## Building the Service (KS05 only)

```bash
mkdir -p build && cd build
cmake ../service
make -j$(nproc)
```

This produces two binaries in `build/`:
- `psi_party` — the main party service
- `psi_dealer` — the trusted key dealer

## Building with YYH26 Support

YYH26 links against pre-built libraries from the experiments directory. You must build those first.

### Step 1: Build YYH26 experiments libraries

```bash
cd experiments/yyh26_ndss_tt-mpsi
bash setup.sh                          # Initialize and build submodules
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```

### Step 2: Build service with YYH26 enabled

```bash
cd build
cmake ../service -DMPSI_BUILD_YYH26=ON
make -j$(nproc)
```

The build will fail with a clear error message if the experiments libraries are not found.

## CMake Options

| Option | Default | Description |
|--------|---------|-------------|
| `MPSI_BUILD_YYH26` | `OFF` | Enable YYH26 TT-MPSI protocol support |
| `MPSI_BUILD_TESTS` | `ON` | Build unit and integration tests |

## Build Targets

| Target | Type | Description |
|--------|------|-------------|
| `psi_party` | Executable | Client-facing + inter-party service |
| `psi_dealer` | Executable | Trusted key dealer (KS05) |
| `mpsi_proto` | Library | Generated protobuf/gRPC code |
| `mpsi_core` | Interface lib | Header-only transport layer |
| `ks05_crypto` | Library | Paillier encryption, polynomial ops |
| `ks05_protocol` | Library | KS05 T-MPSI protocol logic |
| `yyh26_protocol` | Library | YYH26 TT-MPSI (only with `-DMPSI_BUILD_YYH26=ON`) |

## Verifying the Build

After building, run the test suite:

```bash
cd build
ctest --output-on-failure
```

See [[Testing]] for details on available tests and mTLS test setup.

## Building the Experiments

The `experiments/` directory contains standalone reference implementations that build independently from the service. See [[Experiments]] for build instructions for each protocol.
