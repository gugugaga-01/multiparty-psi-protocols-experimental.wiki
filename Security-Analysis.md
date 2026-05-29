# Security Analysis

This repository is experimental cryptographic software. Automated scanners are useful for triage, but they do not prove protocol security. Combine static analysis with manual review of trust boundaries, randomness, serialization, network exposure, and protocol assumptions.

## Fast Static Scan

Install tools:

```bash
sudo apt install flawfinder cppcheck clang-tidy
```

Run `flawfinder`:

```bash
flawfinder --context --columns service experiments
```

Generate HTML:

```bash
flawfinder --context --columns --html service experiments > flawfinder.html
```

Run `cppcheck`:

```bash
cppcheck --enable=all --std=c++20 --suppress=missingIncludeSystem service experiments
```

Generate compile commands for `clang-tidy`:

```bash
cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

Then run targeted checks against changed files or protocol directories.

## Manual Review Checklist

### Service Boundary

- Validate `ComputeIntersection` inputs: element count, party count, threshold, leader address, protocol availability.
- Ensure all participating clients agree on protocol, threshold, party count, and leader address.
- Confirm request size limits are appropriate for deployment.
- Review error messages for accidental data leakage.

### Dealer

- Dealer is trusted for KS05 and BEH21.
- Confirm dealer runs in a trusted environment.
- Confirm key shares and factorization are not logged.
- Confirm dealer TLS mode is not plaintext in deployed environments.

### TLS

- Prefer `--tls-mode mtls` for networked deployments.
- Use generated test certificates only for local testing.
- Avoid `tls` mode when peer authentication matters.
- Remember YYH26 internal cryptoTools TCP channels are not covered by service mTLS.

### Cryptography

- Check randomness sources and deterministic test seeds.
- Review hash truncation and collision implications, especially XZH26's 32-bit service element mapping.
- Confirm Paillier key sizes and threshold assumptions.
- Confirm protocol-specific equal-size set assumptions are enforced before protocol execution.

### Native Code

- Inspect raw buffer operations, casts, and serialization.
- Review lifetime of gRPC stream wrappers and protocol channel pointers.
- Review thread synchronization around member server callbacks.
- Review subprocess handling in `webapp/cluster.py`.

### Webapp

- Treat webapp as a local console, not an internet-facing control plane.
- Check API input validation and size limits.
- Confirm process logs do not contain private input elements in production-like runs.
- Confirm local cluster ports are not exposed unintentionally.

## Interpreting `flawfinder`

`flawfinder` flags dangerous APIs and patterns. For each finding, classify it as:

- real vulnerability
- hardening opportunity
- false positive due to bounded/controlled input
- test-only or vendored code finding

Do not suppress findings until the reasoning is documented.
