# Change log

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). See [MAINTAINERS.md](./MAINTAINERS.md)
for instructions to keep up to date.

## Unreleased

### Added

* added `firebtc tools compare-blocks-rpc` to compare a Firehose block range with the node's `getblock`, converted as the poller does; with `--getblock-verbosity 3` it also checks each transaction's prevouts against its fee
* Publish `proto/` to `buf.build/streamingfast/firehose-bitcoin` on the Buf Schema Registry from CI (`Buf` GitHub workflow): lint and breaking-change checks on pull requests, push on each merge to `develop` and each `v*` tag.

## v1.2.0

### Added

* added flag `--getblock-verbosity` (default 2); 3 adds each input's spent output as `Vin.prevout` (requires Bitcoin Core 23.0+ and an unpruned node; older nodes such as Litecoin Core 0.21 answer as if it were 2, so `prevout` and `fee` stay empty)
* added `Transaction.fee` and `ScriptPubKey.desc`
* added flag `--block-fetch-batch-size` (default 1) to fetch blocks in parallel while catching up; blocks are still emitted in order. The poller opens one RPC client per parallel fetch, since an `rpcclient` in HTTP POST mode sends one request at a time

### Changed

* Bump the `firehose-core` Go module from `v1.18.0` to `v1.23.0`, matching the `firehose-core` base image, and build with Go 1.27.5 (`firehose-core` now requires Go 1.27; 1.27.5 includes the latest CVE fixes).

### Fixed

* the poller no longer exits at start on a chain shorter than 6 blocks (a new regtest chain), where it asked for the finalized block below height 0; genesis is final until then
* `Block.mediantime`, `Block.chainwork`, `ScriptPubKey.address`, `Transaction.blockhash` and `Transaction.blocktime` are now populated; they were always empty. Blocks produced before this release keep them empty: replay from genesis for consistent history

### Security

* Bump `golang.org/x/net` to `v0.64.0` (GO-2026-7051, excessive CPU in IDNA processing) and `golang.org/x/crypto` to `v0.60.0`; `govulncheck` is clean.
* Docker image release tags (`develop`, version, `latest`) are now promoted by the image scan gate (`promote-tags`) only after a clean scan, a vulnerable image can no longer ship under them.

## v1.1.2

### Changed

* Bump `firehose-core` base image to `v1.21.2` in `Dockerfile`.
* Move release process to the sfreleaser draft/publish workflows (`.sfreleaser` now uses the `application` variant with the `native` builder).

### Security

* Scan the Docker image with Docker Scout (critical/high) before publishing the `develop`, version and `latest` tags.
* Bump vulnerable Go dependencies (`grpc`, `otel/sdk`, `otel/trace`, `klauspost/compress`, `x/net`, `x/crypto`, `go-jose`) flagged by `govulncheck`.

## v1.1.1

### Fixed

* fixed `Build docker image` workflow using retired `ubuntu-20.04` runner, which silently stalled every docker publish for 24h and got auto-cancelled (no v1.1.0 image was ever published)

## v1.1.0

### Added

* added flag `--head-block-wait-timeout` (default 30s) to bound a single `waitforblockheight` call

### Changed

* bumped `firehose-core` to v1.18.0, which requires Go 1.26 to build

### Fixed

* replaced the hardcoded 7 minute sleep between head block checks with `waitforblockheight`, falling back to polling when it fails

## v1.0.0

### Added

* added flag `--headers` (repeatable) to allow setting HTTP headers, e.g. "Authorization: bearer aGVsbG8K"
* added support for addresses prefixed by `http://` or `https://`

## v1.0.0-rc.1

### StreamingFast Firehose Bitcoin implementation

* Bitcoin blocks are fully compatible with the RPC blocks
* Bitcoin Block contains all transaction data, including `vins` and `vouts`*
