# YYH26 TT-MPSI Protocol

YYH26 implements threshold-transparent multi-party Private Set Intersection using OPPRF, KKRT OT extension, BFV BOLE, Shamir secret sharing, and CRT packing.

Service protocol ID:

```text
yyh26_tt_mpsi
```

## Status

YYH26 is opt-in in the service:

```bash
cmake .. -DMPSI_BUILD_YYH26=ON -DMPSI_BUILD_XZH26=OFF
```

It cannot be linked into the same `psi_party` binary as XZH26 because both vendor conflicting osuCrypto/cryptoTools symbols.

YYH26 does not use `psi_dealer`.

## Main Components

| Path | Purpose |
|------|---------|
| `service/protocols/yyh26/yyh26_plugin.cpp` | service plugin |
| `service/protocols/yyh26/protocol/tt_mpsi.cpp` | service wrapper/driver |
| `service/protocols/yyh26/protocol/shamir_ss.h` | Shamir secret sharing helpers |
| `service/protocols/yyh26/vendor/` | service-side vendored dependencies/setup |
| `experiments/yyh26/` | standalone YYH26 implementation and upstream submodules |

## Dependencies

Install system packages:

```bash
sudo apt install nasm libmpfr-dev libbenchmark-dev libboost-system-dev libboost-thread-dev
```

Build service dependencies:

```bash
bash service/protocols/yyh26/vendor/setup.sh build/yyh26-deps
```

Configure service:

```bash
mkdir -p build && cd build
cmake .. -DMPSI_BUILD_YYH26=ON -DMPSI_BUILD_XZH26=OFF \
    -DYYH26_DEPS_PREFIX=$PWD/yyh26-deps
make -j$(nproc)
```

## Protocol Sketch

1. Leader distributes Shamir shares through OPPRF.
2. Parties update shares through BOLE-based zero sharing.
3. Members return updated shares through OPPRF.
4. The leader reconstructs over valid threshold subsets and returns matching elements.

The threshold is transparent because the leader can test valid `t`-subsets at reconstruction time.

## Runtime Notes

The service wrapper derives internal TCP ports from the leader ID and extracts hostnames from inter-party addresses. YYH26 internal crypto phases use cryptoTools networking rather than the service gRPC channel abstraction.

For local demos, start `psi_party` with:

```bash
--protocol yyh26_tt_mpsi
```

## Demo

```bash
bash service/demos/yyh26/demo.sh
```

The demo also expects the standalone YYH26 experiment binary. Set these if needed:

```bash
export MPSI_YYH26_BINARY_PATH=/path/to/frontend.exe
export MPSI_YYH26_LIB_PATH=/path/to/libOLE/bin/lib
```

## Standalone Experiment

```bash
cd experiments/yyh26
bash setup.sh
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```

Example:

```bash
./bin/frontend.exe -n 5 -t 2 -m 5 -p 0 &
./bin/frontend.exe -n 5 -t 2 -m 5 -p 1 &
./bin/frontend.exe -n 5 -t 2 -m 5 -p 2 &
./bin/frontend.exe -n 5 -t 2 -m 5 -p 3 &
./bin/frontend.exe -n 5 -t 2 -m 5 -p 4 &
```

## Security Notes

YYH26 is dealerless, but its internal cryptoTools TCP channels are not protected by the service mTLS layer. Protocol cryptography protects plaintext inputs, but network metadata remains visible.
