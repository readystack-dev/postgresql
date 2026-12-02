# Provenance — PostgreSQL (`18.7-CE-ubuntu24.04-r2`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/postgres/postgres
- Revision built: `REL_18_7` (commit `f5c41f6681c910b3f69951bf6fb97c6d74605d25`)
- Source tree: `0ed1d466cd2e03b9799e59833fc5b40f4d1f72a9100c46738a047751b9e41df3` over 7352 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-c`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796178220` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/postgresql:18.7-CE-ubuntu24.04-r2` — index digest `sha256:177ede8f9bbd286f325336e842b4b36bba4e38a362f33dcf34490c03f9c7f271` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:48027d8956114ca89c23e47634605a111e99ea2e91a531bcc3fa58047bfc09db` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/postgresql:18.7-CE-ubuntu24.04-r2`

## Pinned inputs, and why

- 22 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 2, pins in the kit's dockerfiles 5, readystack's build engine 6, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-postgresql-18.7-CE-ubuntu24.04-r2.trail.json`, published beside this archive and signed with the release key (`ReadyStack-postgresql-18.7-CE-ubuntu24.04-r2.trail.json.sigstore`), and readable at https://readystack.dev/products/postgresql/trail/18.7-CE-ubuntu24.04-r2.

