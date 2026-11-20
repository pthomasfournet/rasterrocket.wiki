# OCR Integration

rasterrocket renders each page to an 8-bit grayscale buffer (`RenderedPage`)
that an OCR engine can take without an intermediate image file. This page
covers two local engines, **Tesseract** (through the `leptess` crate) and
**ocrs**, and the scan-preparation steps rasterrocket provides. Cloud and
LLM-based OCR is on [LLM Vision OCR Integration](LLM-Vision-OCR-Integration).

Every Rust sample on this page was compile-checked (`cargo check`, 2026-11-17)
against rasterrocket v2.4.0 (v2.4.1 and v2.5.0 change no API they use) with `leptess` 0.14.0, `ocrs` 0.14.0,
`rten` 0.28.0 and `anyhow` 1; none was run against real model data on that
date.

---

## The page buffer

- `page.pixels.as_u8()` is the gray buffer: `page.width * page.height`
  bytes, top-to-bottom, one byte a pixel, no row padding (stride == width).
  It is `None` only for 16-bit renders (`RasterOptions::depth`).
- `page.dpi` is pixels per physical inch, `/UserUnit` included. Give it to
  the engine: Tesseract assumes 70 dpi without it. (`effective_dpi` was
  removed in v2.0.0; `dpi` is the value it used to hold.)
- `page.diagnostics` tells pages apart: `has_visible_text()` is false for a
  scan whose only text is an invisible OCR layer, `has_images` and
  `has_vector_text` route pages, and `suggested_dpi(min, max)` gives the
  native resolution of a scan's images. See the
  [API reference](https://github.com/pthomasfournet/rasterrocket/blob/master/docs/api-reference.md#pagediagnostics).

300 dpi is the usual resolution for OCR of scans; 150–200 dpi is enough for
born-digital pages. The
[Getting Started DPI table](https://github.com/pthomasfournet/rasterrocket/blob/master/docs/getting-started.md#dpi-guidelines)
has the details.

## Quick comparison

| | Tesseract (`leptess`) | ocrs |
|---|---|---|
| System dependencies | `libtesseract` and `libleptonica` (development packages to build) and language data | None; pure Rust (`rten` runtime), models downloaded separately |
| Taking the page | `set_image` on the raw gray buffer (1 byte a pixel, `width` bytes a row) | `ImageSource::from_bytes` view over the gray buffer; `prepare_input` makes a normalised `f32` copy |
| Threads | `TessApi` is `Send` but not `Sync`: one engine per worker thread | `OcrEngine` is shared across threads behind an `Arc` |
| Resolution | Needs `page.dpi` (`set_source_resolution`) | Not used |
| Word boxes | Yes (hOCR, TSV, ALTO, component boxes) | Word and line rectangles from `detect_words` / `find_text_lines` |

---

## Tesseract via `leptess`

```toml
[dependencies]
rasterrocket = { git = "https://github.com/pthomasfournet/rasterrocket", tag = "v2.5.0" }
leptess = "0.14"
anyhow = "1"
```

```bash
# Debian / Ubuntu
sudo apt install libtesseract-dev libleptonica-dev tesseract-ocr-eng
# macOS
brew install tesseract leptonica
```

Create the engine once and reuse it: initialisation loads the language model
from disk, which costs far more than recognising a page. Do not create one per
page.

`LepTess::set_image_from_mem` is not the call for a rendered page: it hands the
bytes to Leptonica's file reader, so it expects an encoded image file (PNG,
TIFF, …), not raw pixels. The raw buffer goes to Tesseract's `SetImage`
through `TessApi::raw` (`tesseract-plumbing`'s `TessBaseApi::set_image`), with
no encoding step.

### One thread

```rust
use std::path::Path;
use leptess::tesseract::TessApi;
use rasterrocket::{RasterOptions, raster_pdf};

fn ocr_pdf(path: &Path) -> anyhow::Result<Vec<String>> {
    // One engine for the whole document: model data is loaded here, once.
    let mut api = TessApi::new(None, "eng")?;

    let opts = RasterOptions::new(300.0);
    let mut texts = Vec::new();

    for (_page_num, result) in raster_pdf(path, &opts) {
        let page = result?;
        let gray = page.pixels.as_u8().expect("8-bit gray page");
        let (w, h) = (i32::try_from(page.width)?, i32::try_from(page.height)?);

        // Raw 8-bit gray: 1 byte per pixel, `width` bytes per row.
        api.raw
            .set_image(gray, w, h, 1, w)
            .map_err(|e| anyhow::anyhow!("set_image: {e:?}"))?;
        // Pixels per physical inch, /UserUnit included.
        api.set_source_resolution(page.dpi.round() as i32);

        texts.push(api.get_utf8_text()?);
    }
    Ok(texts)
}
```

### Several threads

`render_channel` renders pages into a bounded channel, driven by a thread
of its own and rendered on a private pool of the library; each worker owns its engine and takes pages from the shared
receiver.

```rust
use std::path::Path;
use std::sync::{Arc, Mutex, mpsc};
use std::thread;
use leptess::tesseract::TessApi;
use rasterrocket::{RasterOptions, render_channel};

fn ocr_pdf_parallel(path: &Path, workers: usize) -> anyhow::Result<Vec<(u32, String)>> {
    let opts = RasterOptions::new(300.0);
    // The receiver is not Clone: the workers share it behind a mutex.
    let rx = Arc::new(Mutex::new(render_channel(path, &opts, workers * 2)));
    let (tx_out, rx_out) = mpsc::channel();

    let handles: Vec<_> = (0..workers)
        .map(|_| {
            let rx = Arc::clone(&rx);
            let tx_out = tx_out.clone();
            thread::spawn(move || -> anyhow::Result<()> {
                // TessApi is Send but not Sync: one engine per worker.
                let mut api = TessApi::new(None, "eng")?;
                loop {
                    let item = rx.lock().expect("receiver lock").recv();
                    let Ok((page_num, result)) = item else { break };
                    let page = match result {
                        Ok(p) => p,
                        Err(e) => { eprintln!("page {page_num}: {e}"); continue; }
                    };
                    let gray = page.pixels.as_u8().expect("8-bit gray page");
                    let (w, h) = (i32::try_from(page.width)?, i32::try_from(page.height)?);
                    api.raw
                        .set_image(gray, w, h, 1, w)
                        .map_err(|e| anyhow::anyhow!("set_image: {e:?}"))?;
                    api.set_source_resolution(page.dpi.round() as i32);
                    let _ = tx_out.send((page_num, api.get_utf8_text()?));
                }
                Ok(())
            })
        })
        .collect();

    drop(tx_out);
    let mut results: Vec<(u32, String)> = rx_out.iter().collect();
    for h in handles {
        h.join().expect("worker panicked")?;
    }
    results.sort_by_key(|(n, _)| *n);
    Ok(results)
}
```

`render_channel` returns a `std::sync::mpsc::Receiver`, which is not `Clone`,
hence the mutex; a multi-consumer channel such as `crossbeam-channel` avoids
it. The receiving loop may run on any thread, inside a Rayon pool too:
since v2.5.0 the pages render on the library's own pool, never on a pool
of the caller (before, a receiver drained inside Rayon's global pool could
hang; see the crate documentation of `render_channel`).

**Gray, not bilevel, for Tesseract.** Tesseract's LSTM recogniser reads gray
levels; give it the gray page rather than a binarised one. For uneven
backgrounds, Tesseract's own `thresholding_method` variable (`2` selects
Sauvola in Tesseract 5) or rasterrocket's background normalisation below are
the better tools.

---

## ocrs

```toml
[dependencies]
rasterrocket = { git = "https://github.com/pthomasfournet/rasterrocket", tag = "v2.5.0" }
ocrs = "0.14"
rten = "0.28"
anyhow = "1"
```

ocrs 0.14 loads its models in ONNX format by default (`text-detection.onnx`,
`text-recognition.onnx`); the
[ocrs README](https://github.com/robertknight/ocrs) describes how to download
them. Build `ocrs` and the `rten` crates in release mode: debug builds are very
slow.

### One thread

```rust
use std::path::Path;
use ocrs::{ImageSource, OcrEngine, OcrEngineParams};
use rasterrocket::{RasterOptions, raster_pdf};
use rten::Model;

fn ocr_pdf(path: &Path) -> anyhow::Result<Vec<String>> {
    // Load the models once; this is the expensive step.
    let engine = OcrEngine::new(OcrEngineParams {
        detection_model: Some(Model::load_file("text-detection.onnx")?),
        recognition_model: Some(Model::load_file("text-recognition.onnx")?),
        ..Default::default()
    })?;

    let opts = RasterOptions::new(300.0);
    let mut texts = Vec::new();

    for (_page_num, result) in raster_pdf(path, &opts) {
        let page = result?;
        let gray = page.pixels.as_u8().expect("8-bit gray page");
        // A view over the gray samples (one channel); prepare_input makes
        // the engine's normalised f32 copy.
        let source = ImageSource::from_bytes(gray, (page.width, page.height))?;
        let input = engine.prepare_input(source)?;
        texts.push(engine.get_text(&input)?);
    }
    Ok(texts)
}
```

`get_text` runs `detect_words`, `find_text_lines` and `recognize_text` and
joins the lines; call those three directly for word and line rectangles.

### Several threads

```rust
use std::path::Path;
use std::sync::{Arc, Mutex, mpsc};
use std::thread;
use ocrs::{ImageSource, OcrEngine, OcrEngineParams};
use rasterrocket::{RasterOptions, render_channel};
use rten::Model;

fn ocr_pdf_parallel(path: &Path, workers: usize) -> anyhow::Result<Vec<(u32, String)>> {
    // One engine, shared by every worker.
    let engine = Arc::new(OcrEngine::new(OcrEngineParams {
        detection_model: Some(Model::load_file("text-detection.onnx")?),
        recognition_model: Some(Model::load_file("text-recognition.onnx")?),
        ..Default::default()
    })?);

    let opts = RasterOptions::new(300.0);
    let rx = Arc::new(Mutex::new(render_channel(path, &opts, workers * 2)));
    let (tx_out, rx_out) = mpsc::channel();

    let handles: Vec<_> = (0..workers)
        .map(|_| {
            let engine = Arc::clone(&engine);
            let rx = Arc::clone(&rx);
            let tx_out = tx_out.clone();
            thread::spawn(move || -> anyhow::Result<()> {
                loop {
                    let item = rx.lock().expect("receiver lock").recv();
                    let Ok((page_num, result)) = item else { break };
                    let page = match result {
                        Ok(p) => p,
                        Err(e) => { eprintln!("page {page_num}: {e}"); continue; }
                    };
                    let gray = page.pixels.as_u8().expect("8-bit gray page");
                    let source = ImageSource::from_bytes(gray, (page.width, page.height))?;
                    let input = engine.prepare_input(source)?;
                    let _ = tx_out.send((page_num, engine.get_text(&input)?));
                }
                Ok(())
            })
        })
        .collect();

    drop(tx_out);
    let mut results: Vec<(u32, String)> = rx_out.iter().collect();
    for h in handles {
        h.join().expect("worker panicked")?;
    }
    results.sort_by_key(|(n, _)| *n);
    Ok(results)
}
```

ocrs also parallelises internally with rayon, so more workers than cores
oversubscribe the machine; start with a few and measure.

---

## Preparing scans

These steps exist as library calls and as CLI flags. Each measures the page
first and leaves it unchanged when the measurement declines, so born-digital
pages pass through as rendered. The arithmetic is integer, so the output is
the same on every platform.

| Step | Library | CLI |
|---|---|---|
| Deskew (±6.75°, declines pages without a confident angle) | `RasterOptions::deskew`; the measured angle is `page.skew`; `rasterrocket::deskew::{detect, apply}` on a bitmap | `--deskew` (gray output) |
| Border cleanup: whiten dark strips joined to the page edge | `rasterrocket_camera::find_border_junk`, `BorderMask::whiten` | `--clean-borders` |
| Background normalisation: divide out uneven paper brightness | `measure_background`, `Background::normalize` | `--clean-background` |
| Binarisation: fixed threshold or Sauvola | `binarize(view, Threshold::Fixed(t) \| Threshold::sauvola_at(dpi))` | `--mono --threshold fixed\|sauvola` |
| Camera captures: crop, perspective rectify, spread split, dewarp (experimental) | `rasterrocket_camera::process` with `CameraOptions` | `--crop`, `--rectify`, `--split-spreads`, `--dewarp` |

The CLI runs them in the order crop or rectify → split → dewarp → deskew →
`--clean-borders` → `--clean-background` → `--invert` → threshold. A typical
batch of unevenly lit flatbed scans, written as 1-bit output for archiving:

```bash
rrocket --deskew --clean-borders --clean-background --mono --threshold sauvola --tiff -r 300 scans.pdf out
```

`--mono --png` writes 1-bit PNG, and `--tiffcompression g4` compresses bilevel
TIFF pages with CCITT G4. PNG and JPEG output record the render resolution.

In the library, the camera crate (`rasterrocket-camera`, path
`crates/camera` in the repository, no dependencies) works on any gray
buffer:

```toml
[dependencies]
rasterrocket = { git = "https://github.com/pthomasfournet/rasterrocket", tag = "v2.5.0" }
rasterrocket-camera = { git = "https://github.com/pthomasfournet/rasterrocket", tag = "v2.5.0" }
anyhow = "1"
```

```rust
use std::path::Path;
use rasterrocket::{RasterOptions, raster_pdf};
use rasterrocket_camera::{
    Detected, GrayView, Threshold, background_tile_px, binarize, find_border_junk,
    measure_background,
};

fn prepare(path: &Path) -> anyhow::Result<()> {
    let mut opts = RasterOptions::new(300.0);
    opts.deskew = true; // pages without a confident angle stay as rendered

    for (page_num, result) in raster_pdf(path, &opts) {
        let page = result?;
        let gray = page.pixels.as_u8().expect("8-bit gray page");
        let (w, h) = (page.width as usize, page.height as usize);
        let dpi = page.dpi.round() as u32;

        // Uneven lighting: divide out the measured paper level.
        let mut cleaned = match measure_background(GrayView::packed(gray, w, h), background_tile_px(dpi))? {
            Detected::Found(bg) => bg.normalize(GrayView::packed(gray, w, h))?,
            Detected::Declined(reason) => {
                eprintln!("page {page_num}: background kept ({reason})");
                rasterrocket_camera::GrayPage { width: w, height: h, data: gray.to_vec() }
            }
        };

        // Dark scanner borders: whiten the regions joined to the edge.
        if let Detected::Found(mask) = find_border_junk(cleaned.view())? {
            mask.whiten(&mut cleaned)?;
        }

        // Bilevel copy (0 or 255) for a G4 TIFF or a bilevel-only engine.
        let bilevel = binarize(cleaned.view(), Threshold::sauvola_at(dpi))?;
        let _ = (page.skew, bilevel.data.len());
    }
    Ok(())
}
```

Limits documented with these operations: background normalisation reads a
light photograph as background and flattens its shading, so apply it to
scans, not to pages with a text layer; Sauvola assumes dark ink on light
paper (invert a reversed-out page first) and thresholds a halftoned photograph
dot by dot; border cleanup leaves punch holes and soft gutter shadows; dewarp
corrects vertical displacement only and has been validated on synthetic
curls, not on real captures. Details:
[CLI reference, Scans for OCR](https://github.com/pthomasfournet/rasterrocket/blob/master/docs/cli-reference.md#scans-for-ocr),
[Camera-captured pages](https://github.com/pthomasfournet/rasterrocket/blob/master/docs/cli-reference.md#camera-captured-pages)
and the [camera crate API](https://github.com/pthomasfournet/rasterrocket/blob/master/docs/api-reference.md#rasterrocket-camera-crate--camera-capture-page-cleanup).

---

## Choosing between Tesseract and ocrs

| Situation | Engine |
|---|---|
| Many languages and scripts, right-to-left and CJK text | Tesseract |
| No system libraries (containers, WASM) | ocrs |
| Word boxes and confidences in standard formats (hOCR, ALTO, TSV) | Tesseract |
| A Rust-only build | ocrs |
