# Experiments

The `experiments/` directory contains standalone academic implementations. They are separate from the service layer and are useful for protocol study, benchmarking, and comparison.

## Layout

| Directory | Protocol |
|-----------|----------|
| `experiments/ks05/` | KS05 Threshold MPSI |
| `experiments/beh21/` | BEH21 Threshold MPSI |
| `experiments/xzh26/` | XZH26 EC-ElGamal Bloom OPPRF MPSI |
| `experiments/yyh26/` | YYH26 Threshold-Transparent MPSI |
| `experiments/shared/` | shared crypto/utilities |
| `experiments/tools/` | benchmark scripts |

## Build Through Top-Level CMake

```bash
mkdir -p build && cd build
cmake .. -DBUILD_EXPERIMENTS=ON
make -j$(nproc)
```

Per-protocol toggles:

```bash
cmake .. -DBUILD_EXPERIMENTS=ON -DBUILD_KS05=ON -DBUILD_BEH21=ON -DBUILD_YYH26=OFF
```

## KS05

```bash
mkdir -p build && cd build
cmake .. -DBUILD_EXPERIMENTS=ON -DBUILD_KS05=ON
make -j$(nproc)
```

Binary:

```text
build/experiments/ks05/ks05_t_mpsi
```

Example:

```bash
./ks05_t_mpsi -partyID 2 -numParties 3 -threshold 2 -senderSize 8 -receiverSize 8 -debug
./ks05_t_mpsi -partyID 0 -numParties 3 -threshold 2 -senderSize 8 -receiverSize 8 -debug
./ks05_t_mpsi -partyID 1 -numParties 3 -threshold 2 -senderSize 8 -receiverSize 8 -debug
```

## BEH21

Binary:

```text
build/experiments/beh21/beh21_ot_mpsi
```

Example:

```bash
./beh21_ot_mpsi -partyID 2 -numParties 3 -threshold 2 -senderSize 1000 -receiverSize 1000 -debug
```

## XZH26

XZH26 depends on libsodium, Boost, NTL, GMP, and cryptoTools sources from `experiments/yyh26/upstream`.

```bash
git submodule update --init experiments/yyh26/upstream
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

## YYH26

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

## Benchmark Scripts

Shared benchmark helpers live under `experiments/tools/`:

```bash
python3 experiments/tools/run_benchmark.py --protocol ks05 --numParties 4 --threshold 3 --senderSize 10 --receiverSize 10
python3 experiments/tools/run_multiple_benchmarks.py --protocol beh21 --numParties 5 --threshold 3 --sizes 4 6 8
```
