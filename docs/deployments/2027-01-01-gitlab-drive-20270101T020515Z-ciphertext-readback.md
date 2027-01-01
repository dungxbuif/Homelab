---
type: Deployment
title: GitLab Drive set 20270101T020515Z ciphertext readback
date: 2027-01-01
status: ciphertext-verified-restore-unproven
---

# GitLab Drive set `20270101T020515Z` readback

At about 2027-01-01 06:14–06:19 UTC, Pi5's existing `rclone` runtime listed
the current Google Drive GitLab backup set and streamed every object to an
in-memory SHA-256 sink. No object was downloaded to disk, decrypted, restored,
modified or deleted; no credential file or value was opened or printed.
The Pi5 observer had naturally reported this set complete at 04:45 and
05:45 UTC.

The set contains exactly `COMPLETE`, `checksums.sha256`, `config.tar.age`,
`manifest.json` and `native.tar.age`. `COMPLETE` names the directory's run ID.
The manifest reports GitLab `18.11.14`, 26 repositories, plaintext native tar
size `551239680`, plaintext config tar size `204800`, and
`registry_included: false`.

| Object | Drive size (bytes) | Full streamed SHA-256 | Result |
| --- | ---: | --- | --- |
| `native.tar.age` | 551374456 | `8538435ab48c5dbc85a076764865e73b72b2f0194aadcf028f2ae4469037d778` | Matches `checksums.sha256` and Drive metadata |
| `config.tar.age` | 205048 | `13324ebc46736ecd977c75c7cd9761eeffcda9cf305a45d7eb4d1c65500f90b6` | Matches both |
| `manifest.json` | 172 | `4d7ec431445fd4623d708039b64896f2b83d76284e424a9cceee36909fe48646` | Matches both |
| `checksums.sha256` | 242 | `939f35140ae2f9eab282393724f04bc9024e8a132619f06516c0aa50eea0a6ad` | Matches Drive metadata |
| `COMPLETE` | 17 | `f3444411de8c73e6721a6978fddddf4895f1ee688c334762e2f05c76aa0e19a2` | Matches Drive metadata |

One extra read of `COMPLETE` hit a transient Google Drive `403
rateLimitExceeded` on the shared API project; a bounded retry after a pause
completed with exit code zero and the exact Drive SHA-256 above. The large
archive and other object readbacks had already succeeded. This incident is
evidence for monitoring API quota, not a failed or missing backup set.

**Acceptance limit at the original readback:** encrypted bytes and remote
metadata were verified. The age private key was not tested, no plaintext tar
was inspected, VM120 producer/retention status was not yet available, and no
same-version isolated GitLab restore ran. Registry data remains a separate
class. Keep `#4`, `#10` and `#50` open and do not stop GitLab or its control
path on ciphertext evidence alone.

**Read-only follow-up, 2027-01-02:** VM120 operator SSH succeeded with the
existing key and separate pinned host-key file; the installed backup producer
and sweep SHA-256 hashes match `homelab-ops` source. Both timers are active,
the 2027-01-01 producer and sweep units returned `Result=success`, and the
producer recorded local `last-success` run `20270101T020515Z`. A fresh Drive
read showed `COMPLETE` and the expected four other filenames; the manifest
reports GitLab `18.11.14`, 26 repositories and `registry_included: false`.
This follow-up did not decrypt, restore, alter the backup, or replace the
independent PVE-console host-key attestation still required before the GitLab
upgrade. See the [Stage2 preflight](2027-01-01-postgresql-18-7-upgrade.md#2027-01-02-stage2-read-only-preflight--partial-pass-cutover-hold).

Public docs are unchanged: this is an internal backup readback with no
client-facing behavior change.
