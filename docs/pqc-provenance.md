# Hybrid Post-Quantum Provenance for FortiSOAR CI/CD

When promoting FortiSOAR content packs, playbooks, and configuration exports from development to production, teams can attach hybrid classical + post-quantum signatures (`Ed25519` + `ML-DSA-65` / `ML-DSA-87`, NIST FIPS 204) and enforce fail-closed verification with [Sigweld](https://github.com/javier20dev25/sigweld).

## 1. Initialize Local Trust Environment

```sh
npx sigweld init --dir .sigweld --lineage fortisoar-prod
```

This creates `.sigweld/trust.json`, signed `.sigweld/policy.json`, `.sigweld/bootstrap.json`, `.sigweld/sigweld.config.json`, and gitignored `.sigweld/private/keys.json`.

## 2. Sign Exported Content Manifests

```sh
npx sigweld sign info.json --config .sigweld/sigweld.config.json --freshness --ttl 300 --audience fortisoar-prod --out info.signed.json
```

## 3. Enforce Before Production Promotion

```sh
npx sigweld verify info.signed.json --enforce --config .sigweld/sigweld.config.json
```

For automated admission control across Kubernetes or API gateways, run `sigweld gatekeeper`:

```sh
npx sigweld gatekeeper --config .sigweld/sigweld.config.json --require-freshness --audience fortisoar-prod --port 8787
```

To rotate PQC profiles (`hybrid-ed25519-mldsa65-v1` to `hybrid-ed25519-mldsa87-v1`) or revoke compromised signer keys without modifying CI/CD pipeline code:

```sh
npx sigweld vault rotate-profile hybrid-ed25519-mldsa87-v1 --config .sigweld/sigweld.config.json
```
