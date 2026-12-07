# Temporal Repository Analysis

Reproducible exploratory research on temporal commit-history indicators in GitHub repositories, by GnomeMan4201 / badBANANA Research Collective.

## Reproduce the published results

Download [temporal-public-repro-v1.zip](https://github.com/GnomeMan4201/Temporal-Repository-Analysis/releases/download/v1.0.0/temporal-public-repro-v1.zip) from the [v1.0.0 release](https://github.com/GnomeMan4201/Temporal-Repository-Analysis/releases/tag/v1.0.0). Extract the ZIP and open a terminal in the directory containing `recalculate.py`. Python 3 and its standard library are sufficient; no GitHub credentials, network access or third-party dependencies are required for recalculation.

```bash
python3 recalculate.py historical-minimized.zip comparison-minimized.zip --out reproduced.json
```

On systems with GNU coreutils, verify the extracted files with `sha256sum -c SHA256SUMS` before running. The release archive SHA-256 is:

```
90d7da48bcd0830c7ce5c2d6d70ad51ec91946ebcbb069709711f9f487ee7fda
```

## Expected output

| Measurement | Historical | Comparison |
|---|---:|---:|
| Repositories | 688 | 500 |
| Repository-level commit records | 7,354 | 17,425 |
| R1 | 584 | 3 |
| R2 | 688 | 52 |
| R3 | 687 | 6 |

Total: 1,188 repositories and 24,779 commit records. Among the 381 comparison histories with at least five commits, six meet R3 (1.57%).

## Protocol and limitations

The frozen protocol records both the detection rules and sampling procedure. It explicitly notes that the recent-initialization stratum contains potential software impersonation or redistribution projects. The recent stratum uses the inclusive creation-date query 2026-12-01..2026-12-05 (UTC); the older general and three keyword strata use 2025-07-01..2026-10-31 (UTC).

The planned independent provenance review was not completed before history analysis. Three candidates received preliminary uncertain labels, 497 remained unreviewed, and none was established as a verified negative. The comparison was therefore exploratory, a deviation from the planned full review. Historical coverage is in-sample; comparison triggers are not false-positive rates. The protocol is not an independently timestamped preregistration. Comparison observations span 2026-12-07 01:48:33–02:27:33 UTC (timestamps rounded down to seconds).

The public package preserves stable repository IDs and commit hashes, not anonymous identifiers. It reproduces temporal statistics, not the subsequent tree, diff and release-asset findings. It does not include executable payloads; do not download or run software from the investigated repositories.

The v1.0.0 archive is retained unchanged so the published checksum remains valid. This README supplements its documentation.
