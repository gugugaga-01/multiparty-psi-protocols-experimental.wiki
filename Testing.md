# Testing

The project uses [GoogleTest](https://github.com/google/googletest) (v1.14.0+) with CTest.

## Running Tests

```bash
cd build
ctest --output-on-failure
```

To run a specific test:

```bash
cd build
ctest -R test_paillier --output-on-failure
```

## Test Suite

### KS05 Tests (`service/tests/ks05/`)

| Test File | Description | What It Tests |
|-----------|-------------|---------------|
| `test_paillier.cpp` | Paillier crypto | Key generation, encryption/decryption, homomorphic operations, threshold decryption |
| `test_polynomial.cpp` | Polynomial arithmetic | Polynomial evaluation, multiplication, coefficient operations |
| `test_transport.cpp` | Channel interface | Send/receive bytes and uint64 over in-process channels |
| `test_dkg.cpp` | Distributed key generation | Dealer key generation, share distribution, partial/fused decryption |
| `test_integration.cpp` | In-process protocol | Full KS05 T-MPSI execution without gRPC (direct channel) |
| `test_threshold.cpp` | Threshold PSI | 2-of-3 threshold protocol (elements appearing in >= 2 of 3 parties) |
| `test_grpc_integration.cpp` | Full gRPC integration | 3-party protocol over gRPC with optional mTLS |
| `test_grpc_minimal.cpp` | gRPC connectivity | Basic gRPC channel establishment and message exchange |

### YYH26 Tests (`service/tests/yyh26/`)

| Test File | Description | What It Tests |
|-----------|-------------|---------------|
| `test_tt_mpsi.cpp` | TT-MPSI protocol | YYH26 protocol execution (requires `-DMPSI_BUILD_YYH26=ON`) |

## Port Ranges

Tests use dedicated port ranges to avoid conflicts:

| Test Type | Port Range |
|-----------|------------|
| Insecure gRPC tests | 50070–50072 |
| TLS gRPC tests | 50080–50082 |

## mTLS Test Setup

The gRPC integration tests automatically detect and use mTLS when test certificates are present. To enable mTLS tests:

```bash
# Generate test certificates
bash service/certs/gen_certs.sh 3 service/certs/test

# Run tests (mTLS tests will now execute)
cd build
ctest --output-on-failure
```

Test certificates are generated in `service/certs/test/` and include the same CA, party, and dealer certificates as described in [[mTLS and Certificates]].

## Writing New Tests

Tests are defined in `service/tests/CMakeLists.txt`. To add a new test:

1. Create the test source file in the appropriate subdirectory under `service/tests/`
2. Add the test target in `service/tests/CMakeLists.txt`
3. Link against the required libraries (`ks05_crypto`, `ks05_protocol`, `mpsi_core`, etc.)
4. Register with `add_test()`

Tests use GoogleTest's `TEST()` macro and standard assertions (`EXPECT_EQ`, `ASSERT_TRUE`, etc.).
