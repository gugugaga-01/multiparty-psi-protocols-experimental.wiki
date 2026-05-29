# KS05 T-MPSI Protocol

KS05 implements threshold multi-party Private Set Intersection using Paillier threshold encryption, based on Kissner and Song, CRYPTO 2005.

Service protocol ID:

```text
ks05_t_mpsi
```

## Status

KS05 is always built into the service. It requires the trusted dealer.

## Main Components

| Path | Purpose |
|------|---------|
| `service/protocols/ks05/ks05_plugin.cpp` | service plugin and dealer key fetch |
| `service/protocols/ks05/protocol/t_mpsi.cpp` | protocol implementation |
| `service/protocols/ks05/crypto/paillier.cpp` | Paillier and threshold key generation |
| `service/protocols/ks05/crypto/polynomial.cpp` | polynomial operations |
| `experiments/ks05/` | standalone reference implementation |

## Protocol Sketch

1. Dealer generates Paillier threshold keys and gives each party one secret share.
2. Each party encodes its set as a polynomial whose roots are the elements.
3. The leader encrypts its polynomial coefficients.
4. Members homomorphically combine the encrypted polynomial with their own polynomial and rerandomize.
5. Parties compute blinded derivative/evaluation material for threshold matching.
6. The leader reconstructs and returns elements appearing in at least `threshold` parties.

## Runtime Topology

The service plugin uses a leader plus member chain:

- leader opens gRPC channels to every member
- members also forward through the chain as required by the protocol
- only the leader returns intersection elements to its client

## Dealer Requirement

Start `psi_dealer` before `psi_party`:

```bash
build/service/psi_dealer --parties 3 --listen 127.0.0.1:53050
```

Each `psi_party` must be started with `--dealer 127.0.0.1:53050` for KS05 to be available.

## Demo

```bash
bash service/demos/ks05/demo.sh
bash service/demos/ks05/demo.sh --parties 5 --threshold 3
bash service/demos/ks05/demo.sh --tls
```

## Tests

```bash
ctest --test-dir build -R ks05 --output-on-failure
```

Coverage includes Paillier, polynomial arithmetic, dealer key distribution, serialization, threshold behavior, in-process integration, gRPC, and gRPC mTLS.

## Security Notes

The dealer is trusted and temporarily holds sensitive key material. Use mTLS for non-local deployments. This implementation targets semi-honest participants.
