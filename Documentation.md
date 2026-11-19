# Documentation

The reference documentation lives in the repository and is kept current with
master; this page only indexes it. The wiki holds integration guides and
benchmark records.

## README

[README.md](https://github.com/pthomasfournet/rasterrocket/blob/master/README.md)

| Section | Contents |
|---|---|
| [What's new](https://github.com/pthomasfournet/rasterrocket/blob/master/README.md#whats-new-on-master-unreleased) | The unreleased changes on master, then release summaries, v2.4.0 back to v1.0.0 (v2.4.1 is a hairline fix, in ROADMAP.md) |
| [Crates](https://github.com/pthomasfournet/rasterrocket/blob/master/README.md#crates) | The library, comic-archive, camera and CLI crates |
| [Hardware compatibility](https://github.com/pthomasfournet/rasterrocket/blob/master/README.md#hardware-compatibility) | Tested hardware, untested targets, CPU and GPU support |
| [Build](https://github.com/pthomasfournet/rasterrocket/blob/master/README.md#build) | CPU and GPU builds, `CUDA_ARCH`, feature flags, backend selection, sccache |
| [Testing](https://github.com/pthomasfournet/rasterrocket/blob/master/README.md#testing) | Unit tests and the pixel-diff comparison |
| [Security](https://github.com/pthomasfournet/rasterrocket/blob/master/README.md#security) | Hardening of the parser and decoders, script handling, encrypted input |
| [Performance](https://github.com/pthomasfournet/rasterrocket/blob/master/README.md#performance) | Summary tables (historical); the detail is on [Benchmarks](Benchmarks) |

## docs/

| File | Contents |
|---|---|
| [getting-started.md](https://github.com/pthomasfournet/rasterrocket/blob/master/docs/getting-started.md) | Installation, quick start, Tesseract hand-off, DPI, concurrency, error handling, colour and depth, annotations, security, building the CLI |
| [api-reference.md](https://github.com/pthomasfournet/rasterrocket/blob/master/docs/api-reference.md) | Signatures of the `rasterrocket` API (batch and session entry points, options, pages, diagnostics, errors, `encode_for_gcv`), `rasterrocket-comic`, `rasterrocket-camera`, `rasterrocket-interp`, feature flags and GPU dispatch thresholds |
| [cli-reference.md](https://github.com/pthomasfournet/rasterrocket/blob/master/docs/cli-reference.md) | Every `rrocket` flag: page selection, resolution, output formats, CMYK and colour management, printing and fax, camera and scan preparation, passwords, output destination, backends, environment variables, exit codes, the comparison harness |
| [platforms/linux.md](https://github.com/pthomasfournet/rasterrocket/blob/master/docs/platforms/linux.md) | Linux: installing, GPU, fonts, RAM output, printing and fax |
| [platforms/macos.md](https://github.com/pthomasfournet/rasterrocket/blob/master/docs/platforms/macos.md) | macOS: installing, fonts, RAM output, Vulkan through MoltenVK, known gaps |
| [platforms/other.md](https://github.com/pthomasfournet/rasterrocket/blob/master/docs/platforms/other.md) | FreeBSD, OpenBSD, NetBSD and Windows |

## History

| File | Contents |
|---|---|
| [ROADMAP.md](https://github.com/pthomasfournet/rasterrocket/blob/master/ROADMAP.md) | [Release history](https://github.com/pthomasfournet/rasterrocket/blob/master/ROADMAP.md#release-history) (written per release, with API changes and measurements), current status, known issues, phase records |
| [CHANGELOG.md](https://github.com/pthomasfournet/rasterrocket/blob/master/CHANGELOG.md) | Commit log per release, generated from git history |
