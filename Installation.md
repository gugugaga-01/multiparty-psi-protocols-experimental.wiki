# Installation

There are two supported install paths. Use the Docker Hub image for the fastest web-console setup, or build from source when you need local development, custom compiler flags, experiments, or optional YYH26 builds.

## Option 1: Docker Hub Image

The published image contains the web console, Python client runtime, frontend assets, and prebuilt `psi_party` / `psi_dealer` binaries with KS05, BEH21, and XZH26 enabled.

```bash
docker pull gugugaga001/psinsieme:latest

docker run --rm \
  -p 127.0.0.1:38888:38888 \
  -e PSINSIEME_WEB_HOST=0.0.0.0 \
  -e PSINSIEME_WEB_PUBLIC_BIND=1 \
  gugugaga001/psinsieme:latest
```

Open <http://127.0.0.1:38888>.

For a pinned build, use `gugugaga001/psinsieme:slim-20260530`:

```text
sha256:81453a39cfa76e8794426cef399db69726c598e2272cf36b910d6c221f11005a
```

The command above publishes the container only on host loopback. For non-local exposure, set `PSINSIEME_WEB_TOKEN` and send it as `X-PSINSIEME-Token` on POST APIs.

## Option 2: Build from Source

Install the service dependencies, then build the native service binaries and frontend assets locally.

```bash
sudo apt install build-essential cmake libntl-dev libgmp-dev \
    libgrpc++-dev protobuf-compiler-grpc libprotobuf-dev \
    libsodium-dev libboost-system-dev libboost-thread-dev

git submodule update --init experiments/yyh26/upstream

mkdir -p build && cd build
cmake ..
make -j$(nproc)
cd ..

cd webapp/frontend
npm install
npm run build
cd ..
pip install -r requirements.txt
bash run.sh
```

Open <http://127.0.0.1:38888>.

See [[Building from Source]] for CMake options, optional YYH26 support, and standalone experiment builds.
