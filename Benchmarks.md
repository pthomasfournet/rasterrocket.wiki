# Benchmarks

Measured results for rasterrocket, with the date, version and hardware of
each. The sections under **Current** come from the release notes in
[ROADMAP.md](https://github.com/pthomasfournet/rasterrocket/blob/master/ROADMAP.md#release-history)
for v2.2.0–v2.4.0 (November 2026) and from its current-status notes for the
v2.5.0 GPU-page and Direct3D 12 work. The sections under **Historical** were
recorded from April to May 2026, for v0.1.0–v1.0.0; they have not been re-run,
and several of the GPU paths they measure have since been disabled or removed.
Read them as records of those versions, not as measurements of master.

No benchmark was re-run for this revision of the page (2026-11-17), except the
new Direct3D 12 section (2026-11-19, the v2.5.0 code).

## Hardware

| Machine | CPU | GPU | Used for |
|---|---|---|---|
| Development box (Linux until 2026-11-17, Windows 11 since 2026-11-18) | AMD Ryzen 9 9900X3D, Zen 5, AVX-512, 12 cores / 24 threads, 128 MB L3 (3D V-Cache) | NVIDIA RTX 5070 (Blackwell, `sm_120`); AMD Raphael integrated GPU (RADV, VA-API) | Every current result unless stated; the Direct3D 12 results |
| Intel box (Linux; the development machine since 2026-11-18; Windows for the CUDA 13.5 and UHD 630 runs) | Intel Core i7-8700K, Coffee Lake, AVX2, 6 cores / 12 threads, 12 MB L3 | NVIDIA RTX 2080 SUPER (Turing, `sm_75`), driver 570 for the 2026-11-16 results, 620.70 with CUDA 13.5 since 2026-11-18; Intel UHD 630 (Vulkan, Windows) | AVX2 results; GPU pages |
| Mac | Apple A18 Pro, 8 GB | Its GPU, through MoltenVK | NEON tiers; GPU pages |
| — | — | llvmpipe (Mesa's CPU Vulkan driver), on both Linux machines | GPU-page correctness |

The README's
[tested-hardware table](https://github.com/pthomasfournet/rasterrocket#tested-hardware)
is the reference for what runs where. Other hardware, including M-series
Macs, Intel GPUs under Linux, other NVIDIA cards and datacenter GPUs, is untested. Results
recorded with driver 570 on the RTX 2080 SUPER used a CUDA build from
nvcc 12.4.

---

# Current (November 2026)

## Defaults: the CPU

Every GPU path is opt-in; `--backend auto` (the default) initialises no
Vulkan device, CUDA context, image cache or nvJPEG decoder. The reasons are
measured:

- **GPU start-up costs more than the GPU saves** on the documents measured.
  Warm start-up (`startup_bench`, gpu crate, recorded for v2.2.0): CUDA
  `cuInit` 7 ms, primary context 60 ms, PTX modules 0.2 ms (61 ms with a cold
  JIT cache), first launch 6 ms, nvJPEG decoder 17 ms per thread, nvJPEG2000
  decoder 0.25 ms (62 ms cold); Vulkan device 95–106 ms on the RTX 5070,
  48–50 ms on RADV, 11–15 ms on the A18 Pro under MoltenVK. Before `auto`
  stopped initialising a backend it cost 110–270 ms more than
  `--backend cpu` on every one of 15 test documents except the JPEG 2000
  scans (corpus-02, one page: 283 ms under the old `auto`, 11 ms now).
- **nvJPEG** lost to the 24-thread CPU JPEG decoder; its threshold is
  `u32::MAX`. VA-API JPEG decode shares that threshold, so it is dormant too.
- **nvJPEG2000** is dormant under `auto` since v2.4.0 (RTX 5070, whole
  process, `--gray`, cold decoder build included): on 24-page scan runs it won
  some (Halbwachs pp. 1–24 at 360 dpi: 1141 ms CPU against 911–1115 ms) and
  tied or lost others (qsj-1798 pp. 1–24: 1.04–1.13× the CPU time), and a
  single page lost about 3× to the decoder's cold start. `--backend cuda`
  still sends JPEG 2000 images of at least 2 097 152 px to the device;
  `PDF_RASTER_JPX_THRESHOLD` overrides both.
- **Removed GPU paths.** The device antialiased fill (removed in v2.3.0) lost
  to the CPU at every size measured, and exact-area coverage left it nothing
  to do. The GPU parallel-Huffman JPEG decoder (removed 2026-11-15, in v2.4.0)
  lost about 10× whole-process on gray scans (Vulkan, 20 pages at 600 dpi:
  2.2 s against 0.22 s for `--backend cpu`) and 1.6–8× on the A18 Pro; see the
  [post-mortem](Parallel-Huffman-JPEG-GPU-Postmortem).

What remains on the GPU, all opt-in: the ICC CMYK lookup table
(`gpu-icc`, from 128 000 px, byte-identical to the CPU), the device image
cache (`cache`), NPP deskew (`gpu-deskew`, under `--backend cuda`),
nvJPEG2000 as above, and GPU pages.

## GPU pages (`--gpu-pages`, Vulkan)

`--gpu-pages` renders whole pages on a Vulkan device beside the CPU workers:
exact-area coverage is computed on the device, and text, images, forms,
annotation appearances, path clips and soft masks are drawn there, at 8 and 16
bits. Output is byte-identical to `--backend cpu`: all 3 824 fixture pages
render on the device. Transparency-group forms, blend modes other than Normal,
patterns and shadings, Type 3 glyphs that run their CharProc, overprint, the
wide working space and banded pages stay on the CPU. It is off by default.

Star document (300 stars a page, 150 dpi), v2.4.0 release notes:

| | RTX 5070 | RADV (iGPU) | A18 Pro |
|---|---|---|---|
| One page, one thread: CPU → GPU page | 24.8 → 4.8 ms | 24.8 → 11.0 ms | 21.6 → 11.8 ms |
| Whole process, 40 pages, one thread: CPU / `--gpu-pages` | 1031 / 393 ms | 1031 / 544 ms | 1004 / 312 ms |
| Whole process, 400 pages: CPU / one GPU page / two GPU pages in flight | 2926 / 2134 / 1702 ms (4 threads) | 2926 / 2463 / 1966 ms (4 threads) | 3955 / 3114 / 2614 ms (6 threads) |

Beside all CPU workers the GPU page is level with the CPU on Linux at 24
threads, or slower, and it loses on cheap pages such as plain text; this is
why the default stays on the CPU. A 120-outline A1 page at 360 dpi renders in
674 ms whole-process on the RTX 5070 and 2068 ms on RADV, against 3607 ms on
the CPU.

**Two machines, 2026-11-16.** 5 pages × 300 stars, 150 dpi, one thread:

| | RTX 2080 SUPER + i7-8700K | RTX 5070 + Ryzen 9 9900X3D |
|---|---|---|
| GPU page, total | 10.46 ms | 5.39 ms |
| CPU render | 38.7 ms | 27.1 ms |
| Device raster | 0.67 ms (min 0.26) | 0.20 ms |

This is not a card-to-card comparison. Most of a GPU page's time is the
recording of its paint commands, which runs on the CPU, and the two host
CPUs differ greatly (12 MB L3 against 128 MB of V-Cache, three CPU
generations apart).

**Waiting for the device and several devices (v2.5.0, 2026-11-18).** Every
page that may render on the device now waits for it rather than falling to
the CPU, and the device keeps three buffer sets so two pages stage or read
back while one renders (corpus-05, 601 pages at 300 dpi, 24 threads, all on
the RTX 5070: 2076 ms with one set, 1432 with three). With many threads the
CPU stays faster, by 1.1–4× on the fixtures at 24 threads, since the device
now sets the pace on cheap pages; with few threads the device wins on image
pages (corpus-07, 120 pages at 150 dpi, 4 threads: 724 ms against 793 on the
CPU). `--gpu-devices all` with the RTX 5070 and the RADV iGPU, whole process
at 300 dpi, 24 threads, median of 5 (CPU / RTX alone / both): corpus-04
379 / 1071 / 1029 ms, corpus-05 338 / 1387 / 1178 ms, corpus-07
768 / 847 / 861 ms. On text pages four recording threads keep one RTX-class
device busy; on image pages the CPU's image decode is the bottleneck, so a
second device adds nothing there. Details in ROADMAP.md, "GPU pages wait for
the device" and "GPU pages on several devices".

## GPU pages on Direct3D 12 (Windows, v2.5.0, 2026-11-19)

`--backend d3d12 --gpu-pages` runs the same Slang kernels, compiled to DXIL,
on the Windows in-box Direct3D 12 runtime. Measured on the development box
booted into Windows 11 (RTX 5070 driver, AMD Radeon iGPU, WARP 1.0.22), from
master at d9a6be5c / 424f9881.

Build: `cargo build --release -p rasterrocket-cli --features d3d12,gpu-icc,cache`.
Parity: `rrocket --backend d3d12 --gpu-pages -r 150 --no-ram ...` against
`--backend cpu`, SHA-256 per page (`--d3d12-device 5070|radeon|warp`, or
`--gpu-devices all`). Largest page: `--gpu-pages --band-mib 4096` (one band;
without it the CLI bands the page and renders it on the CPU), timed with
`page_gpu_bench`. Whole process: hyperfine, 5 runs, `-l 64`.

**Parity.** Every page of corpus-01…11 in RGB and gray at 8 and 16 bits,
150 dpi (12 096 pages per variant), is byte-identical to `--backend cpu`, with
no page falling back to the CPU: `--gpu-pages` on the RTX 5070, on the Radeon,
and on both together (`--gpu-devices all`). The same holds for
`--backend d3d12` without `--gpu-pages` (ICC lookup table and image cache).
WARP matched on corpus-01.

**Largest page** (corpus-04 p. 271, 4 640 paint commands, one band), device
raster time from `render_page_timed`:

| | 600 dpi | 1200 dpi |
|---|---|---|
| RTX 5070, D3D12 | 1.17 ms | declined (page over the 2^27-element view limit; renders on the CPU) |
| RTX 5070, Vulkan | 1.18 ms | 4.57 ms |
| Radeon iGPU, D3D12 | 16.85 ms | declined (as above) |
| Radeon iGPU, Vulkan | 18.54 ms | 63.35 ms |

No run came near the Windows GPU timeout (the default is 2 s, configurable); the slowest
device raster was 63 ms; every output was byte-identical to the CPU's.

**Read-back** (RTX 5070, the same page at 600 dpi, 4958 × 7008): the device copy
into the read-back buffer moves 139.0 MB (device word layout) in 2.63 ms
(52.8 GB/s) on both APIs; the host copy of the packed RGB page, 104.2 MB, took
42.6–42.8 ms (2.44 GB/s) before the read-back repacked device pixels a word
at a time. That change (later the same day; corpus-04, first 64 pages at
150 dpi, `page_gpu_bench` per-page medians) cut the host copy of a page from
2.60 to 0.31 ms on Vulkan and 2.68 to 0.29 ms on D3D12 (RTX 5070), and
5.49 to 1.03 ms on the RTX 2080 SUPER; the 600 dpi page was
not re-measured.

**Whole process, D3D12 against Vulkan** (RTX 5070, `--gpu-pages`, 150 dpi,
first 64 pages of each fixture, hyperfine, 5 runs, medians in seconds):

| Fixture | Vulkan | D3D12 | D3D12 / Vulkan |
|---|---:|---:|---:|
| corpus-01 | 0.220 | 0.424 | 1.93 |
| corpus-02 | 0.223 | 0.417 | 1.87 |
| corpus-03 | 0.411 | 0.529 | 1.29 |
| corpus-04 | 0.385 | 0.784 | 2.04 |
| corpus-05 | 0.430 | 0.735 | 1.71 |
| corpus-06 | 1.022 | 1.340 | 1.31 |
| corpus-07 | 0.611 | 0.685 | 1.12 |
| corpus-08 | 0.840 | 0.954 | 1.14 |
| corpus-09 | 0.884 | 1.317 | 1.49 |
| corpus-10 | 0.990 | 1.199 | 1.21 |
| corpus-11 | 0.189 | 0.355 | 1.88 |
| **Sum** | 6.205 | 8.739 | **1.41** |

Most of the gap is a fixed start-up cost: the one-page corpus-11 takes
0.355 s against 0.189 s. The table predates the word-at-a-time read-back;
after it, corpus-04's first 64 pages driven by one thread (hyperfine, 15
runs) went from 541 to 394 ms on Vulkan and from 739 to 580 ms on D3D12. On the timed page itself the two APIs are level
(device raster and copy above). D3D12 never ran on an Intel adapter.

## CPU rasteriser

- **Exact-area antialiasing** (v2.3.0) replaced 4 × 4 supersampling. The
  fill microbenchmark (`cargo run -p bench --bin bench --release`) went from
  6.34 to 4.70 ms, and its gap to `vello_cpu` from 3.9× to 2.85×. Against
  pdfium's corpus (260 scored pages) the median RMSE fell from 4.39 to 1.45.
- **Large pages** (v2.3.0): a 44 × 120 in roll at 360 dpi (15 840 × 43 200
  px, 2.05 GB) renders to TIFF in bands in 28 s with 428 MiB peak RSS, under
  a 768 MiB memory ceiling that stops a one-band render.

---

# Historical (April–May 2026)

## Methodology of the corpus runs

These runs rendered every page of each corpus PDF at **150 DPI** to PPM and
measured wall-clock time, one tool and one PDF at a time. The input was
evicted from the page cache before each timed run
(`posix_fadvise(FADV_DONTNEED)`). Tool versions: rasterrocket v1.0.0 (unless a
table says otherwise), built with `-C target-cpu=native`; pdftoppm (Poppler)
24.02.0 on the Ryzen machine and 25.03.0 on the Intel one. The scripts used
were retired with the `pdf-raster` package name.

**Corpus:** 10 real-world PDFs spanning the common workload categories. Files are not distributed with the repository (see `.gitignore`); the corpus used internally matches fixtures `corpus-01` to `corpus-10`.

| # | Document | File size | Pages | Character |
|---|---|---|---|---|
| 01 | Native text, small | 84 KB | 16 | Light text-only |
| 02 | Native vector + text | 236 KB | 16 | Vector paths + text |
| 03 | Native text, dense | 2.1 MB | 254 | Dense typeset layout |
| 04 | Ebook, mixed | 16 MB | 358 | Mixed text + raster |
| 05 | Academic book | 12 MB | 601 | Images + vector diagrams |
| 06 | Modern layout, DCT | 88 MB | 160 | JPEG-heavy print layout |
| 07 | Journal, DCT-heavy | 168 MB | 162 | Dense JPEG page images |
| 08 | 1927 scan, DCT | 145 MB | 390 | Scanned pages, JPEG |
| 09 | 1836 scan, DCT | 148 MB | 490 | Scanned pages, JPEG |
| 10 | Scan, JBIG2+JPX | 50 MB | 576 | Scanned, JBIG2 + JPEG 2000 |

## CPU-only vs pdftoppm: Ryzen 9 9900X3D (AVX-512) and i7-8700K (AVX2), v1.0.0

Both binaries built without GPU features (`--backend cpu`). pdftoppm ran on
the same machine as each rasterrocket run. rasterrocket uses all cores;
pdftoppm renders on one thread.

| # | Document | Pages | rasterrocket (AVX-512) | pdftoppm | Speedup | rasterrocket (AVX2) | pdftoppm | Speedup |
|---|---|---|---|---|---|---|---|---|
| 01 | Native text, small | 16 | 44 ms | 151 ms | **3.4×** | 320 ms | 461 ms | 0.69× |
| 02 | Native vector + text | 16 | 121 ms | 146 ms | **1.2×** | 466 ms | 428 ms | 0.92× |
| 03 | Native text, dense | 254 | 558 ms | 3 612 ms | **6.5×** | 2 220 ms | 6 999 ms | **3.2×** |
| 04 | Ebook, mixed | 358 | 1 722 ms | 3 787 ms | **2.2×** | 8 256 ms | 7 411 ms | 0.90× |
| 05 | Academic book | 601 | 707 ms | 5 896 ms | **8.3×** | 2 953 ms | 11 485 ms | **3.9×** |
| 06 | Modern layout, DCT | 160 | 2 495 ms | 5 831 ms | **2.3×** | 11 967 ms | 10 632 ms | 0.89× |
| 07 | Journal, DCT-heavy | 162 | 478 ms | 4 853 ms | **10.1×** | 1 682 ms | 8 221 ms | **4.9×** |
| 08 | 1927 scan, DCT | 390 | 10 954 ms | 251 079 ms | **22.9×** | 10 878 ms | 458 768 ms | **42.2×** |
| 09 | 1836 scan, DCT | 490 | 15 772 ms | 339 646 ms | **21.5×** | 11 872 ms | 625 288 ms | **52.7×** |
| 10 | Scan, JBIG2+JPX | 576 | 19 782 ms | 152 353 ms | **7.7×** | 55 349 ms | 309 050 ms | **5.6×** |

- **01–02 (16 pages):** start-up and font initialisation dominate; on the
  AVX2 machine rasterrocket was slower than pdftoppm (0.69–0.92×).
- **08–09 (scans, progressive JPEG):** 390 and 490 independent JPEG decodes
  spread over 24 or 12 threads against pdftoppm's single thread.
- **10 (JBIG2 + JPEG 2000):** at that time JPEG 2000 was decoded by OpenJPEG;
  since v1.4.1 it is decoded by a local fork of `hayro-jpeg2000`.

Since v1.0.0 the renderer has changed in ways that affect these numbers in
both directions (exact-area antialiasing, font substitution and shaping,
colour management, a JPEG decoder fork with libjpeg-accurate IDCT); they have
not been measured on this corpus since.

## VA-API on the Ryzen 9 9900X3D's integrated GPU, May 2026

Build `--features vaapi`, `--backend vaapi`.

| # | Document | Pages | VA-API (iGPU) | CPU-only | vs CPU |
|---|---|---|---|---|---|
| 01 | Native text, small | 16 | 473 ms | 43 ms | 0.09× |
| 02 | Native vector + text | 16 | 170 ms | 122 ms | 0.72× |
| 03 | Native text, dense | 254 | 591 ms | 586 ms | 0.99× |
| 04 | Ebook, mixed | 358 | 1 832 ms | 1 788 ms | 0.98× |
| 05 | Academic book | 601 | 752 ms | 705 ms | 0.94× |
| 06 | Modern layout, DCT | 160 | 2 785 ms | 2 818 ms | 1.01× |
| 07 | Journal, DCT-heavy | 162 | 889 ms | 827 ms | 0.93× |
| 08 | 1927 scan, DCT | 390 | 9 979 ms | 10 312 ms | 1.03× |
| 09 | 1836 scan, DCT | 490 | 17 278 ms | 41 694 ms | **2.41×** |
| 10 | Scan, JBIG2+JPX | 576 | 20 899 ms | 21 235 ms | 1.02× |

Short documents paid VA-API context set-up; the others were within a few per
cent of the CPU, since progressive JPEGs (SOF2) and JBIG2 / JPEG 2000 fall
through to the CPU. The 2.41× on corpus 09 is not hardware decode, since
every frame of that corpus is progressive; the original note attributed it to
different thread scheduling in the CPU run of the VA-API-enabled binary.
VA-API JPEG decode is now dormant (it shares nvJPEG's `u32::MAX` threshold),
so `--backend vaapi` decodes JPEGs on the CPU.

## GPU builds vs pdftoppm

These two tables were recorded with every GPU feature of the time enabled:
nvJPEG, nvJPEG2000 (5070 only), the device antialiased fill (`gpu-aa`, since
removed) and the ICC lookup table. The README dates the RTX 5070 table to
before v0.6.0, version not recorded. The speed-ups are against single-threaded
pdftoppm and do not show the GPU winning: the v0.6.0 benchmark matrix on both
machines found nvJPEG 5–13× **slower** than the 24-thread CPU JPEG decoder on
every DCT-heavy corpus (ROADMAP, Phase 7), which is why nvJPEG is disabled.

**Ryzen 9 9900X3D + RTX 5070 (before v0.6.0):**

| # | Document | Pages | rasterrocket (GPU) | pdftoppm | Speedup |
|---|---|---|---|---|---|
| 01 | Native text, small | 16 | 217 ms | 252 ms | 1.2× |
| 02 | Native vector + text | 16 | 256 ms | 268 ms | 1.05× |
| 03 | Native text, dense | 254 | 4.3 s | 9.8 s | 2.3× |
| 04 | Ebook, mixed | 358 | 7.8 s | 12.4 s | 1.6× |
| 05 | Academic book | 601 | 12.8 s | 16.7 s | 1.3× |
| 06 | Modern layout, DCT | 160 | 11.7 s | 7.3 s | 0.6× |
| 07 | Journal, DCT-heavy | 162 | 3.8 s | 4.9 s | 1.3× |
| 08 | 1927 scan, DCT | 390 | 50 s | 279 s | **5.6×** |
| 09 | 1836 scan, DCT | 490 | 71 s | 356 s | **5.0×** |
| 10 | Scan, JBIG2+JPX | 576 | 19.6 s | 148.9 s | **7.6×** |

**i7-8700K + RTX 2080 SUPER (`sm_75`), May 2026.** No nvJPEG2000 on this
machine; JBIG2 and JPEG 2000 decoded on the CPU.

| # | Document | Pages | rasterrocket (GPU) | pdftoppm | Speedup |
|---|---|---|---|---|---|
| 01 | Native text, small | 16 | 658 ms | 582 ms | 0.88× |
| 02 | Native vector + text | 16 | 806 ms | 610 ms | 0.76× |
| 03 | Native text, dense | 254 | 2 671 ms | 7 256 ms | **2.7×** |
| 04 | Ebook, mixed | 358 | 8 556 ms | 7 554 ms | 0.88× |
| 05 | Academic book | 601 | 3 527 ms | 12 043 ms | **3.4×** |
| 06 | Modern layout, DCT | 160 | 12 219 ms | 11 241 ms | 0.92× |
| 07 | Journal, DCT-heavy | 162 | 14 222 ms | 8 319 ms | 0.58× |
| 08 | 1927 scan, DCT | 390 | 12 284 ms | 473 651 ms | **38.6×** |
| 09 | 1836 scan, DCT | 490 | 14 003 ms | 633 098 ms | **45.2×** |
| 10 | Scan, JBIG2+JPX | 576 | 57 850 ms | 311 040 ms | **5.4×** |

## Vulkan backend, v0.8.0 (RTX 5070 + 9900X3D)

Modes: A `--backend cpu`, D `--backend cuda` (nvJPEG, device AA fill, ICC
lookup table), V `--backend vulkan` (device AA fill). Corpora 01–05 only.
Hyperfine, 5 runs, 1 warm-up, cache evicted between runs.

| # | Document | Pages | A. CPU-only | D. CUDA full GPU | V. Vulkan |
|---|---|---|---|---|---|
| 01 | Native text, small | 16 | 52 ± 1 ms | 254 ± 9 ms | 166 ± 4 ms |
| 02 | Native vector + text | 16 | 19 ± 1 ms | 492 ± 9 ms | 134 ± 3 ms |
| 03 | Native text, dense | 254 | 251 ± 5 ms | 856 ± 11 ms | 371 ± 4 ms |
| 04 | Ebook, mixed | 358 | 373 ± 4 ms | 830 ± 4 ms | 486 ± 5 ms |
| 05 | Academic book | 601 | 887 ± 13 ms | 1234 ± 27 ms | 1018 ± 14 ms |

The CPU was fastest on every corpus. Vulkan was faster than CUDA mode D
largely because D initialised nvJPEG and the ICC table even on documents
without JPEGs. Vulkan output was byte-identical to CUDA (16/16 pages of
corpus-02) and to the CPU (358/358 pages of corpus-04). Vulkan has since run
on AMD (RADV, v1.5.0), Apple (MoltenVK, v2.1.0) and llvmpipe.

## v0.9.0 and v0.9.1 mode comparison (RTX 5070 + 9900X3D)

Mode H / C-huff / V-huff used the GPU parallel-Huffman JPEG decoder, forced on
with `PDF_RASTER_HUFFMAN_THRESHOLD=0`; that decoder and variable no longer
exist. In v0.9.0, mode A ran under load 1.3 and modes D and H under load
27–30, so their absolute numbers are pessimistic.

**v0.9.0:** A CPU only, D CUDA + nvJPEG, H CUDA parallel-Huffman.

| Corpus | A. CPU-only | D. CUDA + nvJPEG | H. CUDA parallel-Huffman | H/A |
|---|---|---|---|---|
| 01 native text small | 39±2 ms | 238±16 ms | 242±10 ms | 6.21× |
| 02 native vector+text | 17±1 ms | 495±20 ms | 221±14 ms | 13.00× |
| 03 native text dense | 212±3 ms | 844±10 ms | 437±9 ms | 2.06× |
| 04 ebook mixed | 256±2 ms | 719±66 ms | 476±6 ms | 1.86× |
| 05 academic book | 562±15 ms | 811±22 ms | 786±13 ms | 1.40× |
| 06 modern layout DCT | 1429±18 ms | 1669±21 ms | 1654±12 ms | 1.16× |
| 07 journal DCT heavy | 768±7 ms | 1040±14 ms | 914±8 ms | 1.19× |
| 08 scan DCT 1927 | 1675±53 ms | 2204±203 ms | 1828±16 ms | 1.09× |
| 09 scan DCT 1836 | 2171±23 ms | 2628±132 ms | 2311±25 ms | 1.06× |
| 10 scan JBIG2+JPX | 17810±247 ms | 18418±550 ms | 18093±262 ms | 1.02× |

**v0.9.1:** A CPU only, C-std CUDA + nvJPEG, C-huff CUDA parallel-Huffman,
V-std Vulkan with CPU JPEG, V-huff Vulkan parallel-Huffman.

| Corpus | A. CPU-only | C-std. CUDA+nvJPEG | C-huff. CUDA Huffman | V-std. Vulkan (CPU JPEG) | V-huff. Vulkan Huffman |
|---|---|---|---|---|---|
| 01 Native text, small | 41 ± 1 ms | 229 ± 18 ms | 243 ± 9 ms | 1 353 ± 12 ms | 1 452 ± 47 ms |
| 02 Native vector + text | 18 ± 1 ms | 497 ± 21 ms | 233 ± 23 ms | 1 343 ± 9 ms | 1 388 ± 23 ms |
| 03 Native text, dense | 231 ± 2 ms | 844 ± 13 ms | 422 ± 9 ms | 2 110 ± 19 ms | 2 181 ± 46 ms |
| 04 Ebook, mixed | 278 ± 3 ms | 743 ± 68 ms | 478 ± 6 ms | 2 207 ± 105 ms | 2 217 ± 14 ms |
| 05 Academic book | 582 ± 12 ms | 806 ± 13 ms | 798 ± 19 ms | 2 295 ± 57 ms | 2 305 ± 31 ms |
| 06 Modern layout, DCT | 1 450 ± 10 ms | 1 684 ± 26 ms | 1 659 ± 20 ms | 4 031 ± 69 ms | 4 005 ± 40 ms |
| 07 Journal, DCT-heavy | 783 ± 5 ms | 1 153 ± 75 ms | 927 ± 11 ms | 2 192 ± 64 ms | 2 186 ± 12 ms |
| 08 1927 scan, DCT | 1 652 ± 89 ms | 2 143 ± 60 ms | 1 929 ± 24 ms | 3 188 ± 93 ms | 2 854 ± 34 ms |
| 09 1836 scan, DCT | 2 859 ± 658 ms | 2 625 ± 56 ms | 2 360 ± 43 ms | 3 121 ± 92 ms | 3 136 ± 14 ms |
| 10 Scan, JBIG2+JPX | 17 616 ± 260 ms | 17 539 ± 365 ms | 17 904 ± 162 ms | 18 129 ± 159 ms | 17 918 ± 372 ms |

The CPU was fastest on 9 of 10 corpora; corpus 09's CPU figure has σ = 658 ms
from background load (v0.9.0's 2 171 ms is more representative). The Vulkan
columns include a per-process start-up the v0.8.0 run did not show.

## CPU-only version history, v0.1.0–v0.9.1 (9900X3D)

CPU backend, 150 dpi, cold cache, built with `-C target-cpu=native` at each
tag. v0.1.0–v0.3.0 used glibc malloc, v0.4.0 and later mimalloc.

| Corpus | v0.1.0 | v0.2.0 | v0.3.0 | v0.4.0 | v0.5.1 | v0.6.0 † | v0.7.0 | v0.8.0 | v0.9.0 | v0.9.1 |
|---|---|---|---|---|---|---|---|---|---|---|
| 01 native text, small | 45 ms | 50 ms | 41 ms | 47 ms | 48 ms | 51 ms ± 1 ms | 55 ms | 41 ms ± 1 ms | 39 ms ± 2 ms | 41 ms ± 1 ms |
| 02 native vector + text | 129 ms | 138 ms | 126 ms | 138 ms | 145 ms | 22 ms ± 3 ms ‡ | 22 ms | 18 ms ± 1 ms | 17 ms ± 1 ms | 18 ms ± 1 ms |
| 03 native text, dense | 598 ms | 622 ms | 591 ms | 599 ms | 595 ms | 254 ms ± 3 ms | 297 ms | 217 ms ± 1 ms | 212 ms ± 3 ms | 231 ms ± 2 ms |
| 04 ebook, mixed | 1 784 ms | 1 944 ms | 1 824 ms | 1 836 ms | 1 916 ms | 382 ms ± 4 ms | 636 ms | 260 ms ± 1 ms | 256 ms ± 2 ms | 278 ms ± 3 ms |
| 05 academic book | 743 ms | 763 ms | 751 ms | 760 ms | 785 ms | 935 ms ± 19 ms ‡ | 1 069 ms | 552 ms ± 7 ms | 562 ms ± 15 ms | 582 ms ± 12 ms |
| 06 modern layout, DCT | 2 663 ms | 2 718 ms | 2 658 ms | 2 698 ms | 2 662 ms | 2 660 ms ± 33 ms ‡ | 2 700 ms | 1 427 ms ± 14 ms | 1 429 ms ± 18 ms | 1 450 ms ± 10 ms |
| 07 journal, DCT-heavy | 768 ms | 776 ms | 761 ms | 760 ms | 757 ms | **689 ms ± 7 ms** | 722 ms | 720 ms ± 12 ms | 768 ms ± 7 ms | 783 ms ± 5 ms |
| 08 1927 scan, DCT | 11 431 ms | 12 882 ms | 12 616 ms | 13 711 ms | 12 601 ms | 2 210 ms ± 291 ms ‡ | 1 994 ms | 1 579 ms ± 11 ms | 1 675 ms ± 53 ms | 1 652 ms ± 89 ms |
| **09 1836 scan, DCT** | **35 502 ms** | **77 132 ms** | **58 232 ms** | **60 137 ms** | **36 661 ms** | **2 540 ms ± 5 ms** | 2 481 ms | 2 095 ms ± 12 ms | 2 171 ms ± 23 ms | 2 859 ms ± 658 ms § |
| 10 scan, JBIG2+JPX | 18 703 ms | 18 405 ms | 18 350 ms | 18 492 ms | 18 069 ms | 18 220 ms ± 55 ms | 17 938 ms | 17 410 ms ± 107 ms | 17 810 ms ± 247 ms | 17 616 ms ± 260 ms |

† v0.6.0 was measured with RAM-backed output (`--ram`, default since then);
earlier versions wrote PPM to a tmpfs path. Hyperfine, 5 runs, 1 warm-up.

‡ Page-count drift: in the v0.6.0 column corpora 02, 05, 06 and 08 rendered a
different page subset (02: 1 page of 16; 05: ~50 of 601; 06: ~30 of 160; 08:
150 of 390), so those rows are not comparable across columns. Corpora 01,
03, 04, 07, 09 and 10 kept their page counts.

§ Corpus 09 at v0.9.1: σ = 658 ms (23 % of the mean) from background load.

**Corpus 09 (progressive JPEG, 490 pages).** v0.2.0 introduced VA-API JPEG
dispatch, and every progressive frame tried VA-API first, failed (VA-API
decodes baseline only) and fell back to the CPU decoder, paying the parse
twice: 35 s at v0.1.0 became 77 s. v0.5.1's SOF-aware routing sent
progressive JPEGs straight to the CPU decoder (36 s).

**v0.6.0** dropped it to 2.5 s with two changes: the in-tree PDF parser
replaced lopdf, whose object loading had held the main thread before workers
could start (corpus 07: 757 → 689 ms cold), and pages were written to a RAM
directory by default, since the temp-file-and-rename pattern parked the
workers in ext4's `auto_da_alloc` on every page. CPU utilisation sampled with
`mpstat` on the v0.6.0 runs:

| Corpus | Pages | CPU avg | CPU peak |
|---|---|---|---|
| 05 academic-book | ~50 | 71% | 71% |
| 06 modern-layout-dct | ~30 | 82% | 99% |
| 07 journal-dct-heavy | 162 | 48% | 48% |
| 08 scan-dct-1927 | 150 | 73% | 94% |
| 09 scan-dct-1836 | 490 | 65% | 100% |
| 10 scan-jbig2-jpx | 576 | 96% | 99% |

Corpora 01–04 finished within `mpstat`'s 1 s sampling window.

---

## Diagnosing low parallelism

Failure modes that cost days of benchmark investigation. Check them before
domain code.

1. **Low CPU utilisation is not proof of I/O.** 20–30 % CPU on a JPEG-heavy
   document can be allocator contention: glibc malloc serialises concurrent
   large allocations on a lock, and the waiting threads show as idle. Check
   per-page times (`rrocket --timings`, per page and thread index on stderr),
   then `perf record -g` for `malloc`, `free`, `_int_malloc` and
   `__lll_lock_wait`. The `rrocket` binary uses mimalloc; a new binary or
   harness should too.
2. **A serial pre-pass before rendering** blocks every worker until it
   finishes. One was removed; per-page preparation belongs on the render
   threads.
3. **GPU decoder serialisation** (historical, nvJPEG being disabled):
   `NVJPEG_BACKEND_HARDWARE` routes every decode through one engine; the
   integration used `GPU_HYBRID`.
4. **VA-API context set-up per frame** (historical, VA-API decode being
   dormant): a context and surface per decode eats the gain on small,
   frequent JPEGs unless contexts are reused.

## Reproducing

The corpus scripts behind the historical tables are retired. The current
tools, as listed in ROADMAP.md's Benchmarking section:

```bash
# Release build (add --features vulkan, or the CUDA features, for GPU runs)
RUSTFLAGS="-C target-cpu=native" cargo build --release -p rasterrocket-cli

# Wall clock against pdftoppm
hyperfine --warmup 3 --runs 8 \
  "target/release/rrocket --no-ram --backend cpu -r 150 $PDF out/p" \
  "pdftoppm -r 150 $PDF ref/p"

# Per-page latency against pdfium, in process, one pinned core
tests/compare/latency.sh -r 150 tests/fixtures/corpus-*.pdf

# Pixel diff against pdftoppm / pdfium
tests/compare/compare.sh -r 150 $PDF

# Fill microbenchmark (raster crate vs vello_cpu)
RUSTFLAGS="-C target-cpu=native" cargo run -p bench --bin bench --release -- --iters 30 --stars 200

# GPU: start-up costs and dispatch crossovers (gpu crate; build with the
# features of the backend measured)
cargo run -p rasterrocket-gpu --release --bin startup_bench
CUDA_ARCH=sm_120 cargo run -p rasterrocket-gpu --release --bin threshold_bench

# GPU pages, production path (needs the vulkan feature)
cargo run -p bench --release --features vulkan --bin page_gpu_bench

# GPU pages on Direct3D 12 (Windows)
cargo run -p bench --release --features d3d12 --bin page_gpu_bench -- --api d3d12

# Linux against Windows on one machine (Linux driver; the Windows driver is
# tests/compare/os_bench.ps1, and the CLI reference's "Cross-OS benchmark"
# section gives the rows and options)
tests/compare/os_bench.sh target/os-bench/linux
target/release/os_bench summarize target/os-bench/linux target/os-bench/windows
```

The corpus fixtures (`tests/fixtures/corpus-01` … `corpus-11`) are gitignored
and not in the repository.
