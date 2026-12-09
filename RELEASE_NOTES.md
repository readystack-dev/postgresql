# PostgreSQL 18.7 — ReadyStack release `18.7-CE-ubuntu24.04-r5`

Generated 2026-12-09 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/postgresql:18.7-CE-ubuntu24.04-r5` (linux/amd64). Index digest `sha256:ffac70df01fe24956f02c9aa9653ad6ddec542aba9361b77dd0b13efc1e85bf7` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:4363cbc3b62d171bc897bf8945ac0f37ee3f4c8242bff3187df0f351039a3af2` [`TARGET_DIGEST.txt`].
- **Upstream:** PostgreSQL 18.7 built from source at `REL_18_7` of https://github.com/postgres/postgres — upstream notes: https://github.com/postgres/postgres/releases/tag/REL_18_7 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `postgres`.
- **Build:** `source-rebuild-c`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `18.7-CE-ubuntu24.04-r4`.

## What changed in this release

- Upstream version unchanged (18.7); ReadyStack rebuild.
- PostgreSQL 18.7 is unchanged from the release this supersedes (18.7-CE-ubuntu24.04-r4); this release rebuilds it. Changes: libc-bin moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.13 (UBUNTU-CVE-2026-136270); libc6 moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.13 (UBUNTU-CVE-2026-136270); libicu74 moves from 74.2-1ubuntu3.2 to 74.2-1ubuntu3.3 (USN-9584-1). Settings, ports and data volumes are those of 18.7-CE-ubuntu24.04-r4: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-09)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `postgres` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/postgresql:18.7-CE-ubuntu24.04-r5` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Never use POSTGRES_HOST_AUTH_METHOD=trust on a reachable network: it disables password checks for every TCP connection.
- **Before exposing this service:** Connections are not encrypted: the image has no server certificate configured, so keep port 5432 on a private network or configure ssl with your own certificate.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:4363cbc3b62d171bc897bf8945ac0f37ee3f4c8242bff3187df0f351039a3af2`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 6 of 6 use cases passed (6 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- **low** (ReadyStack package): Seed data records: The archive's seed-data file says PostgreSQL has no SQL database and keeps its state in 'configuration / Kubernetes resources'. [`RSD-postgresql-2fe23037e6`] (carried from `18.6-CE-ubuntu24.04-r1`, recorded there as `RSD-postgresql-033455999c`)

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/postgresql:18.7-CE-ubuntu24.04-r5
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

