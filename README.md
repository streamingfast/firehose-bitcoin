<a href="https://www.streamingfast.io/">
	<img width="100%" src="assets/firehose-banner.png" alt="StreamingFast Firehose Banner" />
</a>

# Firehose for Bitcoin

[![reference](https://img.shields.io/badge/godoc-reference-5272B4.svg?style=flat-square)](https://pkg.go.dev/github.com/streamingfast/firehose-bitcoin)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

`firehose-bitcoin` simply contains the bitcoin protobuf native types and the bitcoin poller binary. All services (merger, relayer, firehose, substreams, etc..) are ran via the [`firehose-core`](https://github.com/streamingfast/firehose-core) binary  directly.

## Protobuf on the Buf Schema Registry

The `proto/` directory is published as [`buf.build/streamingfast/firehose-bitcoin`](https://buf.build/streamingfast/firehose-bitcoin).

The `Buf` GitHub workflow lints and checks for breaking changes on pull requests, and pushes
to the registry on each merge to `develop` (label `develop`) and on each `v*` tag (labels `v*` and `main`).
To push by hand (needs `buf registry login`): `buf push proto --git-metadata`.

## Contributing

**Issues and PR in this repo related strictly to the Ethereum on StreamingFast.**

Report any protocol-specific issues in their
[respective repositories](https://github.com/streamingfast/streamingfast#protocols)

**Please first refer to the general
[StreamingFast contribution guide](https://github.com/streamingfast/streamingfast/blob/master/CONTRIBUTING.md)**,
if you wish to contribute to this code base.

This codebase uses unit tests extensively, please write and run tests.

## License

[Apache 2.0](LICENSE)
