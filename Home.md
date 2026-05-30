# psinsieme

`psinsieme` contains experimental implementations of multi-party Private Set Intersection (PSI) protocols for research and evaluation.

Private Set Intersection lets multiple parties compute overlap across private input sets without revealing non-matching elements. Several implementations in this repository support threshold PSI, where an element is returned when it appears in at least `t` of `n` parties.

## Protocols

| Protocol ID | Protocol | Reference | Service support | Dealer |
|-------------|----------|-----------|-----------------|--------|
| `ks05_t_mpsi` | KS05 Threshold MPSI | Kissner & Song, CRYPTO 2005 | default | required |
| `beh21_ot_mpsi` | BEH21 Threshold MPSI | Bay et al., IEEE TIFS 2021 | default | required |
| `xzh26_ec_mpsi` | XZH26 EC-ElGamal Bloom OPPRF MPSI | TBD | default | no; runtime DKG |
| `yyh26_tt_mpsi` | YYH26 Threshold-Transparent MPSI | TBD, NDSS 2026 | opt-in | no |

The default service build includes KS05, BEH21, and XZH26. YYH26 is opt-in and cannot be linked into the same `psi_party` binary as XZH26 because both vendor conflicting osuCrypto/cryptoTools symbols.

## Repository Layout

```
psinsieme/
├── experiments/          # Standalone academic implementations and benchmarks
│   ├── shared/           # Shared crypto/utilities
│   ├── ks05/             # KS05 reference implementation
│   ├── beh21/            # BEH21 reference implementation
│   ├── xzh26/            # XZH26 reference implementation
│   ├── yyh26/            # YYH26 implementation and vendored deps
│   └── tools/            # Benchmark runners
├── service/              # gRPC framework, protocol plugins, dealer, tests
│   ├── proto/            # Protobuf definitions
│   ├── core/             # Config, TLS, transport, protocol registry
│   ├── protocols/        # KS05, BEH21, XZH26, YYH26 plugins/logic
│   ├── party/            # `psi_party` binary
│   ├── dealer/           # `psi_dealer` binary
│   ├── clients/python/   # Python client SDK
│   ├── demos/            # End-to-end demo scripts
│   └── tests/            # Unit and integration tests
└── webapp/               # Browser console over the service
    ├── server.py         # HTTP API/static server
    ├── cluster.py        # Local process manager
    └── frontend/         # React/Vite UI
```

## Quick Start

For the fastest setup, run the published Docker image:

```bash
docker pull gugugaga001/psinsieme:latest

docker run --rm \
  -p 127.0.0.1:38888:38888 \
  -e PSINSIEME_WEB_HOST=0.0.0.0 \
  -e PSINSIEME_WEB_PUBLIC_BIND=1 \
  gugugaga001/psinsieme:latest
```

Open <http://127.0.0.1:38888>.

To build locally from source instead:

```bash
mkdir -p build && cd build
cmake ..
make -j$(nproc)
```

See [[Installation]] for both install paths and [[Building from Source]] for CMake options.

## Wiki Contents

- [[Installation]] - Docker Hub image and source-build install paths
- [[Architecture]] - service architecture, plugin registry, and data flow
- [[Building from Source]] - dependencies and CMake options
- [[Running the Protocols]] - demos and manual process setup
- [[Web Console]] - browser UI and local cluster manager
- [[Python Client]] - Python SDK usage
- [[mTLS and Certificates]] - TLS modes and certificate files
- [[Testing]] - CTest, frontend checks, and demos
- [[Experiments]] - standalone protocol implementations and benchmarks
- [[KS05 T-MPSI Protocol]] - Paillier threshold PSI
- [[BEH21 OT-MPSI Protocol]] - Bloom-filter threshold PSI
- [[XZH26 EC-MPSI Protocol]] - EC-ElGamal/Bloom/OPPRF PSI
- [[YYH26 TT-MPSI Protocol]] - threshold-transparent PSI
- [[Security Analysis]] - static analysis and manual review checklist

## Security Model

The implementations target the semi-honest, honest-but-curious setting. This repository is experimental research code, not a hardened production PSI system. Use mTLS for networked deployments, protect dealer key material, and review protocol-specific assumptions before deployment.
