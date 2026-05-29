# XZH26 EC-MPSI Protocol

XZH26 is an EC-ElGamal, Bloom filter, and OPPRF-based multi-party PSI implementation.

Service protocol ID:

```text
xzh26_ec_mpsi
```

## Status

XZH26 is built by default in the service:

```bash
cmake .. -DMPSI_BUILD_XZH26=ON
```

It is dealerless; key generation/distribution happens inside the protocol.

XZH26 cannot be linked into the same `psi_party` binary as YYH26 because both vendor conflicting osuCrypto/cryptoTools symbols. To build YYH26 instead:

```bash
cmake .. -DMPSI_BUILD_YYH26=ON -DMPSI_BUILD_XZH26=OFF
```

## Dependencies

- libsodium for Ristretto255 operations
- Boost system/thread
- NTL/GMP
- cryptoTools and Miracl sources from `experiments/yyh26/upstream`

Initialize the upstream submodule:

```bash
git submodule update --init experiments/yyh26/upstream
```

## Main Components

| Path | Purpose |
|------|---------|
| `service/protocols/xzh26/xzh26_plugin.cpp` | service plugin |
| `service/protocols/xzh26/protocol/ec_mpsi.cpp` | protocol driver |
| `service/protocols/xzh26/crypto/` | point, Bloom filter, MurmurHash helpers |
| `experiments/xzh26/` | standalone implementation |

## Runtime Shape

The service plugin uses a star topology: the leader connects to members through gRPC channels. Members only talk to the leader.

The service hashes input strings to 32-bit protocol elements using MurmurHash3 and maps result elements back to original leader strings.

## Threshold

XZH26 is plain MPSI in the current service and webapp flow. Use `threshold = num_parties`.

The web console locks threshold to `n` for XZH26 and requires all parties to submit equal-size sets.

## Tests

```bash
ctest --test-dir build -R xzh26 --output-on-failure
```

Coverage includes in-process, gRPC, and mTLS gRPC integration tests.

## Standalone Experiment

```bash
cd experiments/xzh26
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```

Example:

```bash
./bin/frontend.exe -n 3 -m 8 -p 0
./bin/frontend.exe -n 3 -m 8 -p 1
./bin/frontend.exe -n 3 -m 8 -p 2
```
