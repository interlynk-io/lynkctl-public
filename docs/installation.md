# Installation and access

Request a lynkctl binary and applicable license from [support@interlynk.io](mailto:support@interlynk.io). This repository does not distribute the implementation or binaries. Use the download location and checksum supplied by Interlynk; a public installer is not assumed here.

Place the approved executable on `PATH`, then verify:

```sh
lynkctl version --json
lynkctl generate --help
```

Release binaries are available for Linux (x86_64, arm64), macOS (arm64, x86_64), and Windows (x86_64). The [example SBOMs](../examples/sboms/README.md) were produced with v0.4.4 on Linux arm64. Record your binary version and checksum when comparing results. Provision the same approved version on your CI runner.

GNU Make projects require GNU Make and any tools the project's Makefiles call. CMake analysis requires an already configured build tree with File API replies. IAR, Keil µVision, and TI CCS metadata parsing does not require the IDE, the compiler, or a license. Building firmware separately may require vendor tools and licenses.

Open-source identification needs a one-time data download: run `lynkctl db download`, or pass a pre-fetched copy with `--oss-index-db` on air-gapped runners.

The [usage guide](usage.md) covers provider selection; the [CI examples](../examples/ci/README.md) assume an already provisioned runner.
