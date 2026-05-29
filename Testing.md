# Testing

## Service Build and CTest

Build from the repository root:

```bash
mkdir -p build && cd build
cmake ..
make -j$(nproc)
ctest --output-on-failure
```

The default test configuration covers:

- config parser
- in-process channels
- Paillier and polynomial primitives
- dealer key distribution
- KS05 integration and gRPC integration
- BEH21 Bloom filter, signed plaintext helpers, integration, and gRPC integration
- XZH26 integration and gRPC integration

YYH26 tests are included only when `MPSI_BUILD_YYH26=ON`.

## Running Specific Tests

```bash
ctest --test-dir build -R ks05 --output-on-failure
ctest --test-dir build -R beh21 --output-on-failure
ctest --test-dir build -R xzh26 --output-on-failure
```

## mTLS Tests

The test suite includes TLS variants for gRPC integrations. Generate test certs if needed:

```bash
bash service/certs/gen_certs.sh 3 service/certs/test
ctest --test-dir build --output-on-failure
```

## End-to-End Demos

```bash
bash service/demos/ks05/demo.sh
bash service/demos/beh21/demo.sh
```

Optional TLS demo:

```bash
bash service/demos/ks05/demo.sh --tls
```

YYH26 demo requires an opt-in YYH26 service build and the YYH26 experiment binary:

```bash
bash service/demos/yyh26/demo.sh
```

## Web Console Checks

```bash
cd webapp/frontend
npm run build
cd ..
bash run.sh
```

Smoke endpoints:

```bash
curl --noproxy 127.0.0.1 http://127.0.0.1:38888/api/health
curl --noproxy 127.0.0.1 http://127.0.0.1:38888/api/cluster/status
```

## Static Analysis

See [[Security Analysis]] for `flawfinder`, `cppcheck`, and manual review guidance.
