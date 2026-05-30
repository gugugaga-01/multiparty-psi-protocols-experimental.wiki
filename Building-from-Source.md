# Building from Source

## Prerequisites

Default service build requirements:

```bash
sudo apt install build-essential cmake libntl-dev libgmp-dev \
    libgrpc++-dev protobuf-compiler-grpc libprotobuf-dev \
    libsodium-dev libboost-system-dev libboost-thread-dev
```

The default build includes XZH26, which uses libsodium, Boost, and the `experiments/yyh26/upstream` submodule for cryptoTools/Miracl sources:

```bash
git submodule update --init experiments/yyh26/upstream
```

To skip XZH26 and avoid those dependencies:

```bash
cmake .. -DMPSI_BUILD_XZH26=OFF
```

YYH26 requires additional dependencies:

```bash
sudo apt install nasm libmpfr-dev libbenchmark-dev
```

## Default Service Build

From the repository root:

```bash
mkdir -p build && cd build
cmake ..
make -j$(nproc)
```

This produces:

```text
build/service/psi_party
build/service/psi_dealer
```

Default service protocols:

```text
ks05_t_mpsi
beh21_ot_mpsi
xzh26_ec_mpsi
```

## CMake Options

| Option | Default | Description |
|--------|---------|-------------|
| `MPSI_BUILD_BEH21` | `ON` | Build BEH21 service plugin |
| `MPSI_BUILD_XZH26` | `ON` | Build XZH26 service plugin |
| `MPSI_BUILD_YYH26` | `OFF` | Build YYH26 service plugin |
| `MPSI_BUILD_TESTS` | `ON` | Build service tests |
| `BUILD_EXPERIMENTS` | `OFF` | Build standalone experiments |
| `BUILD_KS05` | `ON` | Build KS05 experiment when experiments are enabled |
| `BUILD_BEH21` | `ON` | Build BEH21 experiment when experiments are enabled |
| `BUILD_YYH26` | `OFF` | Build YYH26 experiment when experiments are enabled |
| `YYH26_DEPS_PREFIX` | unset | Install prefix for YYH26 service dependencies |

XZH26 and YYH26 are mutually exclusive in one service binary:

```bash
cmake .. -DMPSI_BUILD_YYH26=ON -DMPSI_BUILD_XZH26=OFF
```

## YYH26 Service Build

Build the vendored YYH26 dependencies first:

```bash
bash service/protocols/yyh26/vendor/setup.sh build/yyh26-deps
```

Then configure service support:

```bash
mkdir -p build && cd build
cmake .. -DMPSI_BUILD_YYH26=ON -DMPSI_BUILD_XZH26=OFF \
    -DYYH26_DEPS_PREFIX=$PWD/yyh26-deps
make -j$(nproc)
```

## Standalone Experiments

```bash
mkdir -p build && cd build
cmake .. -DBUILD_EXPERIMENTS=ON
make -j$(nproc)
```

Experiment binaries are emitted under `build/experiments/<protocol>/`.

## Web Console Build

After building `psi_party` and `psi_dealer`:

```bash
cd webapp/frontend
npm install
npm run build
cd ..
pip install -r requirements.txt
bash run.sh
```

The console serves the built UI and API on <http://127.0.0.1:38888> by default.

## Docker Runtime Image

The Dockerfile is runtime-only: build `build/service/psi_party`, `build/service/psi_dealer`, and `webapp/frontend/dist/` first, then build the image:

```bash
docker build -t psinsieme .
```

The published image documented in the repository is `gugugaga001/psinsieme:latest`; the pinned slim build is `gugugaga001/psinsieme:slim-20260530`.
