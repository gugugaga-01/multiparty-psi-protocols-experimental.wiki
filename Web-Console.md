# Web Console

The web console is a browser UI over the same `psi_party` and `psi_dealer` binaries used by the shell demos.

## Components

| Path | Purpose |
|------|---------|
| `webapp/server.py` | stdlib HTTP server for static UI and JSON API |
| `webapp/cluster.py` | local `psi_dealer`/`psi_party` process manager |
| `webapp/frontend/` | React/Vite frontend |
| `service/clients/python/` | Python SDK used by the web API |

## Build and Run

### Docker Hub image

```bash
docker pull gugugaga001/psinsieme:latest

docker run --rm \
  -p 127.0.0.1:38888:38888 \
  -e PSINSIEME_WEB_HOST=0.0.0.0 \
  -e PSINSIEME_WEB_PUBLIC_BIND=1 \
  gugugaga001/psinsieme:latest
```

Open <http://127.0.0.1:38888>. For a pinned build, use `gugugaga001/psinsieme:slim-20260530` (`sha256:81453a39cfa76e8794426cef399db69726c598e2272cf36b910d6c221f11005a`).

### Build from source

Build the service first:

```bash
mkdir -p build && cd build
cmake ..
make -j$(nproc)
```

Build the frontend and start the web server:

```bash
cd webapp/frontend
npm install
npm run build
cd ..
pip install -r requirements.txt
bash run.sh
```

Open <http://127.0.0.1:38888>.

## Modes

### Demo

Demo mode is a coordinator view. It can auto-start a local cluster, submit one request per party, and compare the result against known overlap.

Defaults:

- dealer at `127.0.0.1:53050` when the selected protocol needs a dealer
- inter-party ports `127.0.0.1:53000 + i`
- client ports `127.0.0.1:53100 + i`

### Practical

Practical mode is a single-party form. The browser acts as one data owner and submits elements to one already-running `psi_party` endpoint.

## Protocol Availability

The UI only shows protocols compiled into `build/service/psi_party`. `webapp/cluster.py` scans the binary for known protocol IDs:

```text
ks05_t_mpsi
beh21_ot_mpsi
yyh26_tt_mpsi
xzh26_ec_mpsi
```

If a protocol is not built, the UI hides it and the API reports a clear error for direct calls.

## Important Runtime Rules

- KS05 and BEH21 use the trusted dealer.
- XZH26 and YYH26 are dealerless.
- BEH21 and XZH26 require equal-size party sets in the webapp to avoid protocol aborts.
- XZH26 is plain MPSI in the UI, so threshold is locked to `n`.
- XZH26 and YYH26 cannot both be compiled into one `psi_party`.

## API Smoke Checks

```bash
curl --noproxy 127.0.0.1 http://127.0.0.1:38888/api/health
curl --noproxy 127.0.0.1 http://127.0.0.1:38888/api/cluster/status
```

The status endpoint reports whether binaries exist and which protocols are available.

## Configuration

Environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `PSINSIEME_WEB_HOST` | `127.0.0.1` | bind address |
| `PSINSIEME_WEB_PORT` | `38888` | listen port |
| `PSINSIEME_WEB_LOG` | `INFO` | log level |

Logs are written to stderr and `webapp/logs/server.log`. Cluster process logs are also placed under `webapp/logs/`.
