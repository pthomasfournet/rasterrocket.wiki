# rasterrocket

A fast PDF and comic-archive rasteriser, as a Rust library and a command,
that turns pages into pixel buffers in process, on the CPU (AVX-512, AVX2,
NEON) or the GPU (CUDA, Vulkan, and Direct3D 12 on Windows), and also writes
image files, prints and faxes. By default a page is an 8-bit grayscale buffer
for an OCR engine such as Tesseract; RGB, RGBA, gray and alpha, and CMYK
pages, 16 bits per sample and output ICC profiles are options. The command-line tool is `rrocket`.

This wiki holds integration guides and benchmark records. The reference
documentation lives in the repository; the [Documentation](Documentation)
page indexes it.

## Quick start

The project is distributed through GitHub only. Add the library as a git
dependency, pinned to a release tag:

```toml
[dependencies]
rasterrocket = { git = "https://github.com/pthomasfournet/rasterrocket", tag = "v2.5.0" }
```

`rasterrocket` and `rasterrocket-cli` were published to crates.io once, at
1.0.1, and the registry was then abandoned. Those versions are frozen and many
releases behind; do not depend on them or install them from there.

```rust
use std::path::Path;
use rasterrocket::{RasterOptions, raster_pdf};

fn main() -> Result<(), rasterrocket::RasterError> {
    let opts = RasterOptions::new(300.0); // 300 dpi, all pages, 8-bit gray

    for (page_num, result) in raster_pdf(Path::new("document.pdf"), &opts) {
        let page = result?;
        let gray: &[u8] = page.pixels.as_u8().expect("8-bit page");
        println!(
            "page {page_num}: {}x{} px at {} dpi, {} bytes",
            page.width,
            page.height,
            page.dpi,
            gray.len()
        );
        // gray: width × height samples, top-to-bottom, no row padding.
    }
    Ok(())
}
```

- `RasterOptions` is `#[non_exhaustive]`: start from `RasterOptions::new(dpi)`
  or `RasterOptions::default()` and assign the fields you change
  (`first_page`, `last_page`, `pages`, `deskew`, `depth`, `color`, …).
- `RenderedPage::pixels` is a `Pixels` enum: `as_u8()` for 8-bit pages,
  `as_u16()` under `depth = SampleDepth::Sixteen`. `page.format` names the
  layout (`PixelFormat::Gray8` by default).
- `page.dpi` is pixels per physical inch, the page's `/UserUnit` included.
  Pass it to the OCR engine. (`effective_dpi` was removed in v2.0.0.)

The CLI is built from a clone:

```bash
git clone https://github.com/pthomasfournet/rasterrocket
cd rasterrocket && cargo build --release -p rasterrocket-cli   # target/release/rrocket
```

An x86 build needs the `nasm` assembler; the
[Getting Started](https://github.com/pthomasfournet/rasterrocket/blob/master/docs/getting-started.md#dependencies)
guide lists the build dependencies and the GPU feature builds.

## Library entry points

| Symbol | Use |
|---|---|
| `raster_pdf(path, &opts)` | Iterator of `(page_num, Result<RenderedPage, RasterError>)` |
| `raster_pdf_from_bytes(bytes, &opts)` | The same, for a PDF held in memory |
| `render_channel(path, &opts, capacity)` | Renders into a bounded channel from a thread of its own, on a private pool, so OCR workers run while later pages render; it may be drained from inside a Rayon pool |
| `open_session` + `render_page_gray` / `render_page_rgb_with` / `render_page_bands` | A document opened once, pages rendered on demand from any thread, with regions, per-axis resolution, cancellation and banded rendering of pages larger than memory (`SessionConfig`, `RenderParams`) |
| `encode_for_gcv(&page, &GcvBudget)` | A grayscale JPEG fitted to Google Cloud Vision's request limit |
| `rasterrocket-comic`'s `open_comic` | `.cbz` / `.cb7` / `.cbt` / `.cbr` archives as the same `RenderedPage` stream |
| `rasterrocket-camera` | Cleanup of camera captures and OCR preparation of scans on gray buffers |

Full signatures are in the
[API reference](https://github.com/pthomasfournet/rasterrocket/blob/master/docs/api-reference.md).

## What it covers

A summary; the [README](https://github.com/pthomasfournet/rasterrocket#readme)
and [ROADMAP.md](https://github.com/pthomasfournet/rasterrocket/blob/master/ROADMAP.md#release-history)
give the details per release.

- **PDF content:** fonts (embedded TrueType, OpenType, CFF and Type 1 parsed
  in Rust; non-embedded fonts substituted and shaped for complex scripts),
  images (JPEG, JPEG 2000, JBIG2, CCITT and the other filters), shadings,
  patterns, soft masks, transparency groups, overprint simulation, layers,
  annotations and form fields, and encrypted documents behind an opt-in
  decryption gate. Damaged files are recovered where possible; per-page
  problems are reported in `PageDiagnostics`.
- **Output:** gray, gray and alpha, RGB, RGBA or CMYK at 8 or 16 bits; ICC
  output profiles, a wide working space and soft proofing; page boxes and
  rotation. The CLI writes PPM, PGM, PBM, PNG (1-bit with `--mono --png`),
  JPEG and TIFF, prints (`--print`: CUPS on Linux and macOS, GDI on Windows)
  and writes or sends fax documents.
- **Scans and OCR preparation:** `--deskew`, `--clean-borders`,
  `--clean-background` and `--threshold sauvola`; camera-capture crop,
  perspective rectification, spread splitting and an experimental dewarp
  (see [OCR Integration](OCR-Integration#preparing-scans)).
- **GPU (opt-in; defaults stay on the CPU):** CUDA 13 (nvJPEG2000, ICC
  lookup table, NPP deskew, image cache; nvJPEG is wired but disabled) and
  Vulkan (image cache, ICC lookup table, and `--gpu-pages`, which renders
  whole pages on the device byte-identical to `--backend cpu`; since v2.5.0
  `--gpu-devices` spreads them over several devices). `auto` initialises no
  GPU at start-up. Since v2.5.0 the CUDA and Vulkan features also build on
  Windows, and Direct3D 12 runs there (`--backend d3d12`: ICC lookup table,
  image cache, `--gpu-pages`). See [Benchmarks](Benchmarks) for what the
  GPU paths measured.

## Tested hardware

From the README's [tested-hardware table](https://github.com/pthomasfournet/rasterrocket#tested-hardware):
AMD Ryzen 9 9900X3D (AVX-512) with an RTX 5070 and its AMD integrated GPU
(RADV, VA-API); Intel i7-8700K (AVX2) with an RTX 2080 SUPER, under Linux and under Windows (CUDA 13.5 and Vulkan), and its UHD 630 under Windows (Vulkan); the 9900X3D machine under Windows 11 (RTX 5070, Radeon iGPU and WARP, Direct3D 12); an Apple A18 Pro
(NEON, Vulkan through MoltenVK); llvmpipe; and GitHub's Linux, macOS and
Windows runners (no GPU; the Windows runner runs Direct3D 12 on a pinned
WARP). Anything else, including M-series Macs, Intel GPUs under Linux,
other NVIDIA cards and datacenter GPUs, is untested.

## Integration guides

| Guide | Engines |
|---|---|
| [OCR Integration](OCR-Integration) | Tesseract (via `leptess`), ocrs, scan preparation |
| [LLM Vision OCR Integration](LLM-Vision-OCR-Integration) | Google Cloud Vision, OpenAI, Mistral OCR, a self-hosted model through vLLM |
