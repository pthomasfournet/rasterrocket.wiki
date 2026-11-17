# LLM Vision OCR Integration

rasterrocket renders pages; these services read them. This page shows how to
send rendered pages to **Google Cloud Vision**, the **OpenAI** Responses API,
**Mistral OCR**, **DeepSeek** through the OpenCode CLI, and a self-hosted
vision model behind vLLM. For local OCR
without network calls see [OCR Integration](OCR-Integration).

rasterrocket is not a client of any of these services: it performs no HTTP,
authentication or batching. The service details below (endpoints, request
fields, quotas) were checked against each provider's documentation on
2026-11-17. Prices, model names and limits change; this page gives no prices.
See each provider's pricing page.

> **Privacy.** A page sent to a cloud API leaves the machine and is processed
> on the provider's servers. Check your data-processing terms before sending
> confidential documents.

---

## Encoding a page: `encode_for_gcv`

`rasterrocket::encode_for_gcv(&page, &GcvBudget::default())` turns an 8-bit
gray `RenderedPage` into a baseline grayscale JPEG (`GcvImage`: `jpeg` bytes,
`quality`, `width`, `height`; `to_base64()` for inline use), with no image
crate. It lowers the JPEG quality, and downscales only if it must, until the
base64 form fits Cloud Vision's 10 MB request limit, and returns
`GcvError::Unfittable` rather than an oversized payload. The same JPEG serves
the other services below; their own size limits are on their documentation
pages. `encode_for_gcv` refuses pages that are not `PixelFormat::Gray8`
(`GcvError::NotGray`).

Leave `RasterOptions::deskew` off for Cloud Vision, which deskews internally.

The Rust samples on this page were compile-checked (`cargo check`, 2026-11-17)
against rasterrocket master at v2.4.0 with:

```toml
[dependencies]
rasterrocket = { git = "https://github.com/pthomasfournet/rasterrocket", tag = "v2.4.0" }
anyhow = "1"
reqwest = { version = "0.12", default-features = false, features = ["json", "rustls-tls"] }
tokio = { version = "1", features = ["full"] }
serde_json = "1"
futures = "0.3"   # Cloud Vision sample only
```

They were not run against the services. The Python samples were
syntax-checked only. They read JPEG pages written by the CLI:

```bash
mkdir -p out
rrocket --gray --jpeg -r 300 scan.pdf ./out/page    # out/page-1.jpg, out/page-2.jpg, …
```

(A path-like prefix such as `./out/page` writes where it says; a bare stem
such as `out` writes to a temporary RAM directory that is removed on exit.
`--jpegopt quality=N` sets the JPEG quality.)

---

## Google Cloud Vision

`DOCUMENT_TEXT_DETECTION` returns the full text with its structure: blocks,
paragraphs, words and symbols, each with a bounding box and a confidence.

Quotas from the [Cloud Vision quotas page](https://docs.cloud.google.com/vision/quotas)
(checked 2026-11-17): 1 800 requests a minute by default, at most 16 images
per `images:annotate` request, 20 MB per image file and 10 MB per JSON
request; the last is the limit `GcvBudget::default()` encodes, since inline
images travel as base64 inside the JSON. Pricing:
[cloud.google.com/vision/pricing](https://cloud.google.com/vision/pricing).

### Rust

```rust
use std::path::Path;
use rasterrocket::{GcvBudget, RasterOptions, encode_for_gcv, render_channel};

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let api_key = std::env::var("GOOGLE_CLOUD_VISION_API_KEY")?;
    let client = reqwest::Client::new();

    let opts = RasterOptions::new(300.0); // deskew off: Cloud Vision deskews itself
    let budget = GcvBudget::default();    // 10 MB of base64 per request

    let mut tasks = Vec::new();
    // render_channel's Receiver is blocking: drain it outside the async tasks.
    for (page_num, result) in render_channel(Path::new("scan.pdf"), &opts, 8) {
        let b64 = encode_for_gcv(&result?, &budget)?.to_base64();
        let client = client.clone();
        let api_key = api_key.clone();

        tasks.push(tokio::spawn(async move {
            let body = serde_json::json!({
                "requests": [{
                    "image": { "content": b64 },
                    "features": [{ "type": "DOCUMENT_TEXT_DETECTION" }]
                }]
            });
            let resp: serde_json::Value = client
                .post("https://vision.googleapis.com/v1/images:annotate")
                .query(&[("key", api_key.as_str())])
                .json(&body)
                .send()
                .await?
                .error_for_status()?
                .json()
                .await?;
            let text = resp["responses"][0]["fullTextAnnotation"]["text"]
                .as_str()
                .unwrap_or("")
                .to_owned();
            anyhow::Ok((page_num, text))
        }));
    }

    let mut results = Vec::new();
    for task in futures::future::join_all(tasks).await {
        results.push(task??);
    }
    results.sort_by_key(|(n, _)| *n);
    for (page_num, text) in &results {
        println!("=== Page {page_num} ===\n{text}\n");
    }
    Ok(())
}
```

The sample sends one request per page. For large batches, group up to 16
images per request and cap the number of requests in flight (a
`tokio::sync::Semaphore`) below the rate quota.

### Python

```python
import concurrent.futures
import pathlib

from google.cloud import vision

def ocr_page(client: vision.ImageAnnotatorClient, path: pathlib.Path) -> str:
    response = client.document_text_detection(
        image=vision.Image(content=path.read_bytes())
    )
    return response.full_text_annotation.text

def ocr_pages(paths: list[pathlib.Path]) -> list[str]:
    client = vision.ImageAnnotatorClient()
    with concurrent.futures.ThreadPoolExecutor(max_workers=16) as pool:
        return list(pool.map(lambda p: ocr_page(client, p), paths))

pages = sorted(pathlib.Path("out").glob("page-*.jpg"), key=lambda p: int(p.stem.split("-")[-1]))
for path, text in zip(pages, ocr_pages(pages)):
    print(f"=== {path.name} ===\n{text}\n")
```

`google-cloud-vision` authenticates with Application Default Credentials
(`gcloud auth application-default login`, or `GOOGLE_APPLICATION_CREDENTIALS`
naming a service-account key).

---

## OpenAI (Responses API)

A vision-language model returns a transcription as text: no bounding boxes
and no per-word confidences, and its output can depart from the page. Use it
where context matters more than literal, positioned text; use Cloud Vision or
a local engine where coordinates or exact transcription are needed.

Request format from OpenAI's
[images and vision guide](https://developers.openai.com/api/docs/guides/images-vision)
(checked 2026-11-17): `POST https://api.openai.com/v1/responses` with an
`input` message whose content holds an `input_text` item and an
`input_image` item; `image_url` takes a `data:image/jpeg;base64,…` URL;
`detail` is `low`, `high`, `original` or `auto` (default), depending on the
model. Choose a current vision-capable model from the
[models page](https://developers.openai.com/api/docs/models); the samples read
it from `OPENAI_MODEL` rather than naming one.

### Rust

```rust
use std::path::Path;
use rasterrocket::{GcvBudget, RasterOptions, encode_for_gcv, raster_pdf};

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let api_key = std::env::var("OPENAI_API_KEY")?;
    let model = std::env::var("OPENAI_MODEL")?; // a vision-capable model ID
    let client = reqwest::Client::new();

    let opts = RasterOptions::new(300.0);
    let budget = GcvBudget::default();

    for (page_num, result) in raster_pdf(Path::new("scan.pdf"), &opts) {
        let b64 = encode_for_gcv(&result?, &budget)?.to_base64();
        let body = serde_json::json!({
            "model": model,
            "input": [{
                "role": "user",
                "content": [
                    { "type": "input_text",
                      "text": "Transcribe all text in this document image exactly as it appears." },
                    { "type": "input_image",
                      "image_url": format!("data:image/jpeg;base64,{b64}"),
                      "detail": "high" }
                ]
            }]
        });
        let resp: serde_json::Value = client
            .post("https://api.openai.com/v1/responses")
            .bearer_auth(&api_key)
            .json(&body)
            .send()
            .await?
            .error_for_status()?
            .json()
            .await?;

        // The raw response lists `output` items; the SDKs' `output_text`
        // joins their `output_text` parts.
        let text: String = resp["output"]
            .as_array()
            .into_iter()
            .flatten()
            .flat_map(|item| item["content"].as_array().into_iter().flatten())
            .filter(|part| part["type"] == "output_text")
            .filter_map(|part| part["text"].as_str())
            .collect();
        println!("=== Page {page_num} ===\n{text}\n");
    }
    Ok(())
}
```

### Python

```python
import base64
import os
import pathlib

from openai import OpenAI

client = OpenAI()  # reads OPENAI_API_KEY
model = os.environ["OPENAI_MODEL"]  # a vision-capable model ID

def ocr_page(path: pathlib.Path) -> str:
    b64 = base64.b64encode(path.read_bytes()).decode()
    response = client.responses.create(
        model=model,
        input=[{
            "role": "user",
            "content": [
                {"type": "input_text",
                 "text": "Transcribe all text in this document image exactly as it appears."},
                {"type": "input_image",
                 "image_url": f"data:image/jpeg;base64,{b64}",
                 "detail": "high"},
            ],
        }],
    )
    return response.output_text
```

Respect the provider's rate limits: back off on HTTP 429 and honour
`Retry-After`.

---

## Mistral OCR

Mistral's OCR service has its own endpoint, `POST https://api.mistral.ai/v1/ocr`
(not the chat-completions endpoint), with the model `mistral-ocr-latest` and a
`document` of type `image_url` (a URL or a base64 data URL) or
`document_url` (a PDF). The response lists `pages`, each with its text as
`markdown`. Checked against the
[OCR API reference](https://docs.mistral.ai/api/endpoint/ocr) and the
[OCR guide](https://docs.mistral.ai/capabilities/document_ai/basic_ocr/) on
2026-11-17. Pricing: [mistral.ai/pricing](https://mistral.ai/pricing).

### Rust

```rust
use std::path::Path;
use rasterrocket::{GcvBudget, RasterOptions, encode_for_gcv, raster_pdf};

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let api_key = std::env::var("MISTRAL_API_KEY")?;
    let client = reqwest::Client::new();

    let opts = RasterOptions::new(300.0);
    let budget = GcvBudget::default();

    for (page_num, result) in raster_pdf(Path::new("scan.pdf"), &opts) {
        let b64 = encode_for_gcv(&result?, &budget)?.to_base64();
        let body = serde_json::json!({
            "model": "mistral-ocr-latest",
            "document": {
                "type": "image_url",
                "image_url": format!("data:image/jpeg;base64,{b64}")
            }
        });
        let resp: serde_json::Value = client
            .post("https://api.mistral.ai/v1/ocr")
            .bearer_auth(&api_key)
            .json(&body)
            .send()
            .await?
            .error_for_status()?
            .json()
            .await?;

        // One entry in `pages` for an image; its text is Markdown.
        let text = resp["pages"][0]["markdown"].as_str().unwrap_or("");
        println!("=== Page {page_num} ===\n{text}\n");
    }
    Ok(())
}
```

### Python

```python
import base64
import os
import pathlib

from mistralai.client import Mistral

client = Mistral(api_key=os.environ["MISTRAL_API_KEY"])

def ocr_page(path: pathlib.Path) -> str:
    b64 = base64.b64encode(path.read_bytes()).decode()
    response = client.ocr.process(
        model="mistral-ocr-latest",
        document={"type": "image_url", "image_url": f"data:image/jpeg;base64,{b64}"},
    )
    return response.pages[0].markdown
```

The Python SDK (`mistralai`) imports the client from `mistralai.client`, as
in Mistral's current examples.

---

## OpenCode with DeepSeek

[OpenCode](https://github.com/anomalyco/opencode) (MIT; the repository moved
from `sst/opencode`) is an open-source coding agent with a terminal interface
and a non-interactive `opencode run` command. With DeepSeek as its provider it
can transcribe a rendered page: `opencode run --file` attaches the page image,
and DeepSeek's `deepseek-flash` model reads it. Like the OpenAI sample, this
returns free text, with no bounding boxes or confidences.

Checked on 2026-11-17 against OpenCode's V2 documentation
([install](https://opencode.ai/docs/),
[`run`](https://opencode.ai/docs/cli/commands/),
[attachments](https://opencode.ai/docs/attachments/),
[providers](https://opencode.ai/docs/cli/providers/),
[agents](https://opencode.ai/docs/agents/),
[permissions](https://opencode.ai/docs/permissions/)) and DeepSeek's
documentation ([models](https://api-docs.deepseek.com/quick_start/pricing),
[vision](https://api-docs.deepseek.com/guides/vision),
[OpenCode integration](https://api-docs.deepseek.com/quick_start/agent_integrations/opencode)):

- Of DeepSeek's two API models, `deepseek-flash` supports vision and
  `deepseek-v4-pro` does not. The vision guide lists reading text from
  screenshots among its uses and accepts JPEG, PNG, GIF and WebP. The legacy
  names `deepseek-v4-flash` and `deepseek-v4-flash-vision-exp` are still
  accepted, but are served by the current Flash model.
- OpenCode passes PNG, JPEG, GIF and WebP attachments to the model as images,
  and warns that a text-only model may reject them.
- DeepSeek resizes every image before inference to a total of roughly
  1300 × 1300 pixels, at most 1024 tokens an image. By default OpenCode first
  scales an attachment down to fit 2000 × 2000 pixels and 5 MiB of base64
  (`media.image` in `opencode.jsonc`). A page rendered at 300 dpi therefore
  reaches the model at well under 300 dpi. An A4 or Letter page at
  `-r 150` fits OpenCode's limits unchanged, and DeepSeek still reduces it to
  about 1.7 megapixels, roughly 130 dpi on A4.

### Setup

Install OpenCode by one of the methods on its
[install page](https://opencode.ai/docs/), for example
`npm install -g @opencode/cli`. Connect DeepSeek interactively with `/connect`
in the TUI (choose `deepseek`, enter the API key), or with
`opencode auth login deepseek`. Alternatively, give the server the
`DEEPSEEK_API_KEY` environment variable: OpenCode's provider catalog,
[models.dev](https://models.dev/api.json), names that variable for its
`deepseek` provider. `opencode models` lists the model references. The
DeepSeek vision model is `deepseek/deepseek-flash`.

The default `build` agent allows every tool, shell included. For
transcription the model needs no tools, so define an agent that denies them
all, in `~/.config/opencode/agents/ocr.md`:

```md
---
description: Transcribes attached page images
mode: primary
permissions:
  - action: "*"
    resource: "*"
    effect: deny
---

Transcribe all text in the attached page image exactly as it appears, in
reading order. Output only the transcription, with no commentary.
```

OpenCode's attachments page says it reads each attachment before it admits
the prompt; its documentation does not tie that to the tool rules. That the
page still reaches the model under this agent was not tested.

### Shell

```bash
mkdir -p out text
rrocket --gray --jpeg -r 150 scan.pdf ./out/page

# DEEPSEEK_API_KEY must be set in the environment (or connect with /connect instead).
for f in out/page-*.jpg; do
    opencode run --standalone --agent ocr --model deepseek/deepseek-flash \
        --file "$(realpath "$f")" \
        "Transcribe the attached page." \
        > "text/$(basename "$f" .jpg).txt"
done
```

rrocket pads page numbers to the width of the page count, so the glob lists
the pages in order. `--standalone` starts a private server for each command,
which picks up `DEEPSEEK_API_KEY` from the shell. To use the shared background
server instead, store the key once with
`opencode service set env DEEPSEEK_API_KEY "$DEEPSEEK_API_KEY"`, or connect
an account, and drop `--standalone`. Add `-f N -l M` to render a page range.

The `rrocket` line was run (2026-11-17; a Letter page at `-r 150` gives a
1275 × 1650 gray JPEG of about 50 KB). The OpenCode loop was not run: OpenCode
was not installed and no DeepSeek request was made. Before you rely on the redirected files, check what `opencode run`
writes to standard output in your version. `opencode run --help` lists the
other flags (`--format json` gives newline-delimited JSON).

The model is also reachable without OpenCode. DeepSeek's endpoint
`https://api.deepseek.com/chat/completions` takes the OpenAI chat-completions
format, with the page as an `image_url` part holding
`data:image/jpeg;base64,…` (see the vision guide). The bytes from
`encode_for_gcv` can be sent there as well. With
[model content safety](https://api-docs.deepseek.com/guides/safety) turned on
(`safety_check`, off unless set), DeepSeek reviews the images, and a blocked
image ends the response with a refusal. Pricing:
[api-docs.deepseek.com/quick_start/pricing](https://api-docs.deepseek.com/quick_start/pricing).

---

## Self-hosted: vLLM

An open-weight vision model served by vLLM exposes an OpenAI-compatible
chat-completions endpoint on the local machine; no page leaves it. Mistral's
Pixtral 12B (`mistralai/Pixtral-12B-2409`, Apache 2.0) is one such model; its
[model card](https://huggingface.co/mistralai/Pixtral-12B-2409) gives the
command:

```bash
vllm serve mistralai/Pixtral-12B-2409 --tokenizer_mode mistral --limit_mm_per_prompt 'image=4'
```

Requests go to `http://localhost:8000/v1/chat/completions` in the
chat-completions format, an `image_url` content part holding
`{"url": "data:image/jpeg;base64,…"}`. The GPU memory needed depends on the
model and vLLM's settings; see the vLLM and model documentation. This path has
not been tested with rasterrocket.

---

## Choosing

| | Local (Tesseract, ocrs) | Cloud Vision | OpenAI | Mistral OCR | OpenCode + DeepSeek | Self-hosted (vLLM) |
|---|---|---|---|---|---|---|
| Pages leave the machine | No | Yes | Yes | Yes | Yes | No |
| Word bounding boxes | Yes | Yes | No | See the provider's documentation | No | Depends on the model |
| Output | Text, hOCR, ALTO, TSV (Tesseract) | Text with layout structure | Free text | Markdown per page | Free text | Free text |
| Cost | Compute only | Per page; see pricing page | Per token; see pricing page | Per page; see pricing page | Per token; see pricing page | Compute only |
