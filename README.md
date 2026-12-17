<p align="center">
  <img src="assets/banner.svg" alt="Post Quantum Email Encryption Migration Checker banner" width="1280">
</p>

<h1 align="center">Post Quantum Email Encryption Migration Checker</h1>

<p align="center"><strong>Assess declared email encryption estates for post-quantum migration: S/MIME and PGP algorithm inventory, gateway support, key discovery and archive re-encryption. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Email archives are harvest-now-decrypt-later targets. This tool turns a declared mail system posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: quantum cryptography.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 post_quantum_email_encryption_migration_checker.py examples/sample-hardened.json
python3 post_quantum_email_encryption_migration_checker.py examples/sample-exposed.json --format json
python3 post_quantum_email_encryption_migration_checker.py examples/sample-critical.json --format csv --output report.csv
python3 post_quantum_email_encryption_migration_checker.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "mail_systems": [
    {"id": "mail-system-1", "criticality": "critical",
     "email_crypto_inventoried": true, "gateway_pqc_support": false}
  ]
}
```

Each mail system declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `email_crypto_inventoried` | critical | 20 | Email crypto not inventoried |
| `gateway_pqc_support` | critical | 16 | Gateway lacks post-quantum support |
| `archive_reencryption_planned` | high | 14 | Archive re-encryption not planned |
| `key_discovery_ready` | high | 12 | Key discovery not ready |
| `interop_tested` | high | 12 | Interoperability not tested |
| `fallback_policy_defined` | medium | 10 | Fallback policy not defined |
| `user_client_support` | medium | 10 | Client support not verified |
| `migration_timeline_documented` | low | 6 | Migration timeline not documented |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
