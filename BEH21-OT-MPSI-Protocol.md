# BEH21 OT-MPSI Protocol

BEH21 is the Bloom-filter optimized threshold MPSI protocol based on Bay et al., IEEE TIFS 2021.

Service protocol ID:

```text
beh21_ot_mpsi
```

## Status

BEH21 is built by default in the service:

```bash
cmake .. -DMPSI_BUILD_BEH21=ON
```

It uses the same trusted Paillier dealer model as KS05 and the same gRPC inter-party channel abstraction.

## Main Components

| Path | Purpose |
|------|---------|
| `service/protocols/beh21/beh21_plugin.cpp` | service plugin and dealer setup |
| `service/protocols/beh21/protocol/ot_mpsi.cpp` | protocol implementation |
| `service/protocols/beh21/crypto/bloom_filter.h` | Bloom filter helper |
| `service/protocols/beh21/third_party/smhasher/` | MurmurHash3 implementation |
| `experiments/beh21/` | standalone reference implementation |

## Dealer Use

BEH21 requires `psi_dealer`. At party startup, the plugin fetches:

- Paillier public key
- this party's threshold secret key share

If no dealer is configured, the BEH21 plugin is unavailable in that `psi_party` process.

## Input Handling

The service hashes string elements into 16-byte BEH21 elements with MurmurHash3 and keeps a local reverse map so the leader can return original input strings.

The web console enforces equal-size input sets for BEH21 because the hashing/OT machinery expects matching set sizes for stable end-to-end runs.

## Run Demo

```bash
bash service/demos/beh21/demo.sh
bash service/demos/beh21/demo.sh --parties 3 --threshold 2
bash service/demos/beh21/demo.sh --tls
```

## Tests

```bash
ctest --test-dir build -R beh21 --output-on-failure
```

Coverage includes:

- Bloom filter behavior
- signed plaintext helper logic
- in-process integration
- gRPC integration
- gRPC mTLS integration

## Security Notes

BEH21 inherits the trusted-dealer assumption from the Paillier setup. The dealer temporarily holds key material and must run in a trusted environment. Runtime transport should use mTLS outside local testing.
