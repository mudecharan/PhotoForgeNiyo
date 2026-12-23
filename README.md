# Photo Crop & Compress — Project Report

**Proof-of-work submission for the Niyo Solutions — Product Builder Internship**

| | |
|---|---|
| **Deliverable** | A live web page: upload any photo → auto-crop to 4:6 portrait → compress under 2 MB → download |
| **Built as** | Single static page (`index.html`, ~27 KB, 537 lines) — HTML + CSS + vanilla JavaScript |
| **Processing** | 100% client-side. No server, no upload, no backend. Zero bytes of the user's photo leave the device. |
| **Key interview question addressed** | *"How would you handle a 10 MB sideways HEIC upload?"* — answered in depth in **Section 7** and **Figure 3** |

---

## Table of contents

1. [Executive summary](#1-executive-summary)
2. [Requirements breakdown](#2-requirements-breakdown-jd--to--code)
3. [Research: tool selection and where each tool is used](#3-research-tool-selection-and-where-each-tool-is-used)
4. [System architecture](#4-system-architecture)
5. [User flow](#5-user-flow)
6. [Technical deep dive](#6-technical-deep-dive)
7. [The headline question: a 10 MB sideways HEIC upload](#7-the-headline-question-a-10-mb-sideways-heic-upload)
8. [Testing plan](#8-testing-plan)
9. [Deployment: making it a live link](#9-deployment-making-it-a-live-link)
10. [Privacy, security, and performance](#10-privacy-security-and-performance)
11. [Roadmap: connecting to Niyo's V1 scope](#11-roadmap-connecting-to-niyos-v1-scope)
12. [Interview talking points & FAQ](#12-interview-talking-points--faq)
13. [References](#13-references)

---

## 1. Executive summary

The brief asked for a *barebones* web page with four jobs: **upload → crop 4:6 → compress < 2 MB → download**, plus a credible answer to a hard follow-up: *what happens when someone drops a 10 MB sideways HEIC photo into it?*

The design decision that shapes everything else: **do all image processing in the browser.** The photo never touches a server. That single choice:

- **Simplifies deployment** to "put a static file on a host" (no backend to build, run, or secure).
- **Solves the privacy problem** for free — no photo upload, no storage, no breach surface. (Niyo's own positioning is *"privacy first — your data never leaves your device."*)
- **Scales to zero marginal cost** — image processing is the user's CPU, not yours. A million users cost the same as one: one static file.
- **Forces an honest answer to the HEIC question**, because browser-native APIs cannot decode HEIC. That is where the interesting engineering lives (Sections 6.2 and 7).

The result is a fully working page — drag-and-drop upload, HEIC decoding via WebAssembly, PDF page rendering via pdf.js, EXIF rotation baked into pixels, an interactive 4:6 crop with drag-to-pan and rotate, a binary-search compression loop with automatic downscale fallback, **on-device OCR text extraction (Tesseract.js)**, and a download button — packaged as a single file anyone can open. Every tool is free and runs locally: JPG, PNG, PDF and iPhone HEIC are all handled without a server. (Architecture diagram in Section 4; the full decision flow for the HEIC edge case is in Section 7.)

---

## 2. Requirements breakdown (JD → code)

Every line of the brief maps to a specific mechanism in the build:

| # | Brief requirement | Implementation | Where in code |
|---|---|---|---|
| 1 | *"lets a user upload any photo"* | `<input type="file">` + full-area drag-and-drop, `accept` includes HEIC/HEIF. "Any" is taken literally: JPEG, PNG, WebP, GIF, HEIC/HEIF, plus a magic-byte fallback for mislabelled files. | `#dropzone`, `#file`, `#app` |
| 2 | *"auto-crops it to a 4:6 portrait aspect ratio"* | Computes the largest centered rectangle of ratio 4:6 that fits the decoded image, renders it into a Canvas; user may drag to reposition and rotate 90°. | `computeCropRect()`, `drawStage()` |
| 3 | *"compresses it under 2 MB"* | Encodes via `canvas.toBlob()`; probes the quality floor, then **binary-searches JPEG quality**; if the floor is still too large, **downscales dimensions** and retries. Guarantee: output ≤ target, with ~2% headroom. | `compressToTarget()`, `encode()` |
| 4 | *"and downloads it"* | `URL.createObjectURL(blob)` + `<a download>` click, auto-cleans the object URL. Filename encodes the result: `photo-4x6-1365x2048.jpg`. | `download()` |
| 5 | *"ready to explain a 10 MB sideways HEIC upload"* | Section 7 of this report + a working decision flow (Figure 3). The page itself implements every step: format sniffing, lazy WASM decode, orientation correction, memory-safe single-file processing. | `isHeic()`, `decodeToImage()`, `getOrientation()` |
| 6 | *"Feel free to use AI to build it"* | Built with AI assistance; the differentiator is that the design decisions are research-backed and the author can defend every one of them (this document). | — |
| 7 | **JD pipeline spec:** *"handling JPG, PNG, PDF, and iPhone HEIC"* | All four handled client-side: native decode (JPG/PNG/WebP/GIF), `heic2any` WASM (HEIC), `pdf.js` page render (PDF — **added** beyond the bare brief). | `isPdf()`, `renderPdfFirstPage()` |
| 8 | **JD pipeline spec:** *"automatically resize/compress files to strict specs"* | Resize to max-dimension cap + binary-search compression to a strict byte target (2 MB default, also 1 MB / 512 KB / 256 KB). | `processImage()`, `compressToTarget()` |
| 9 | **JD pipeline spec:** *"vision LLM / OCR APIs … extract structured data from user uploads"* | **OCR added:** `Tesseract.js` (WASM) extracts text from the uploaded photo **on-device, free** — no API key, no cost, no upload. Vision-LLM tier discussed honestly in Section 3.3. | `extractText()`, `ocrWorker` |

---

## 3. Research: tool selection and where each tool is used

### 3.1 The master tool matrix

The rule of thumb used throughout: **the smallest tool that is correct on every browser the brief targets.** The matrix below is the heart of the "what tools, when, where, why" question.

| Step | Tool chosen | **When it runs** | **Where it runs** | Why this tool (and not the alternative) |
|---|---|---|---|---|
| File selection | **File API** (`<input type=file>`) + drag-and-drop (`dragover`/`drop`) | Once, on user action | Browser, main thread | Universal, zero dependencies. Frameworks add nothing here. |
| Format sniffing | **Magic bytes** (first 12 bytes: `ftyp` brand) + filename extension | On every upload, *before* decode | Browser, main thread | iOS Safari sometimes reports **empty `file.type`** for HEIC. Extension and MIME are hints; the bytes are ground truth. |
| HEIC/HEIF decode | **`heic2any`** (WebAssembly port of *libheif*) | **Only if** the file is HEIC — loaded lazily via CDN script injection | Browser, **Web Worker–style WASM heap** | Chrome/Firefox/Edge cannot decode HEIC natively (HEVC patent/licensing). No browser-native alternative exists. Alternatives rejected: server-side `libheif` (breaks the no-upload rule), Sharp/ffmpeg-wasm (heavier than needed). |
| Standard image decode | **`createImageBitmap(file, { imageOrientation: 'from-image' })`** | On every non-HEIC upload (and after HEIC conversion) | Browser, off main thread where supported | Fastest native decode; `'from-image'` automatically applies EXIF orientation. Fallback: `<img>` (also applies EXIF via CSS `image-orientation: from-image`, now the default) + a hand-rolled EXIF reader for the Canvas path. |
| EXIF orientation read | **Minimal APP1/Exif parser** (`getOrientation()`, ~40 lines) | JPEG uploads where `createImageBitmap` is unsupported | Browser, main thread | Browsers auto-rotate `<img>` elements but **`canvas.drawImage()` needs the orientation handled explicitly** or the crop would run on sideways pixels. Parsing tag `0x0112` only — not a full EXIF library — keeps it dependency-free. |
| Crop geometry | **Pure JS math** (`computeCropRect()`) | On every crop recalculation (crop change, rotate, resize) | Browser, main thread | Trivial arithmetic; a library would be a liability. |
| Cropping + rendering | **Canvas 2D API** (`drawImage` with source rect) | On every re-render | Browser, main thread | The only standard API that turns a decoded bitmap into an encoded output file. |
| Compression search | **Binary search over JPEG quality 0–100**, with a **quality-floor probe first** and **dimension downscale as fallback** | On every "Compress" click (~6–9 encodes typical) | Browser, main thread | JPEG size is *non-linear and non-monotonic-ish* in quality — linear scanning wastes 10–15 encodes. Binary search finds the highest quality that fits in ≤7 steps. Floor probe fails fast when even q=50 is too big. |
| **OCR / text extraction** | **`Tesseract.js` v5** (WASM port of the Tesseract engine) | **Only when** the user clicks "Extract text" — lazy-loaded; first run also fetches the `eng` language model (~10 MB, then cached) | Browser, **Web Worker** (Tesseract runs in its own worker; main thread stays responsive) | The only mature **free, on-device** OCR: 100+ languages, no API key, no quota, no photo upload. Alternatives: paid cloud OCR APIs (Google Vision, AWS Textract — cost + privacy), or native `BarcodeDetector` (not text). |
| **PDF input** | **Mozilla `pdf.js`** (`pdfjs-dist`) — `getDocument` → `getPage(1)` → `page.render()` onto a canvas | **Only when** a `.pdf` is picked — lazy-loaded ES module + its worker | Browser, **Web Worker** (pdf.js parses off-thread) | Free, open-source (Apache-2.0), the engine behind Firefox's PDF viewer. Renders page 1 at ~2400 px long edge with a white backdrop, then the *same* crop/compress pipeline runs — one pipeline, four input formats. Alternatives: server-side pdftoppm (breaks no-upload), paid PDF SDKs. |
| Encoder | **`canvas.toBlob(cb, type, quality)`** (JPEG default, WebP option) | Inside the compression loop | Browser, native encoder | Native encoders are SIMD-accelerated and far faster than JS encoders. PNG is deliberately **not** a compression option — see Section 6.5. |
| Output transport | **Blob + `URL.createObjectURL` + `<a download>`** | Once, on download click | Browser | Standard download with a controlled filename; no data-URL memory blowups for multi-MB files. |
| Hosting | **Static host** (Vercel / Netlify / GitHub Pages / any web server) | At deploy time | CDN edge | Because there is no backend, deployment is `git push`. No runtime cost, no servers to babysit. |
| Testing | Manual cross-browser matrix (Section 8) + browser devtools | Before each release | Dev machine | The blast radius is one file; manual testing of the actual risky paths (HEIC, EXIF) is higher-signal than unit tests for canvas bytes. |

### 3.2 Alternatives considered and rejected
| Alternative | Tempting because… | Why rejected |
|---|---|---|
| **Server-side pipeline** (upload → Sharp/Python Pillow → send back) | "Real" image processing, full format support | Breaks the barebones brief, adds upload/storage/security/privacy surface, and costs money at scale. The whole point of the brief is that this *can* be client-side. |
| **Squoosh-style app** (Google's image tool) | Proven WASM codec stack | Overkill for one crop+compress flow; dozens of codecs, huge bundle, more complexity to explain than the brief warrants. |
| **ffmpeg.wasm** | Decodes everything | ~30 MB wasm download for a task needing ~100 KB (libheif). First-paint and mobile cost is unacceptable. |
| **UI framework** (React/Vue) | Familiar structure | One page, no server state, no routing — a framework's runtime cost buys nothing. Vanilla JS keeps the file openable by double-click and the explanation honest. |
| **Cloud image APIs** (Imgix, Cloudinary) | Zero client code | Photos would leave the device; requires keys, quotas, and network — contradicts the privacy story and the "no backend" simplicity. |
| **Quality-only compression** (fixed q=75) | Simplest possible | No guarantee of < 2 MB. For a detailed 12 MP photo, q=75 can still land above target; for a flat photo it needlessly destroys quality. Search + fallback is the correct general solution. |

### 3.3 JD V1 scope → free in-browser toolchain (the "add them also, free" mapping)

The full JD V1 scope names five workstreams. The table maps each to the **free, browser-native** implementation — what this build already does, what it just added, and where the honest server boundary sits:

| JD V1 workstream | Free in-browser tools (used here) | Status in this build | Honest boundary |
|---|---|---|---|
| **Omnichannel intake & checkout** — "secure user uploads, dynamic forms" | File API + drag-drop, magic-byte sniffing, 50 MB guard, zero-upload processing | ✓ Upload intake implemented (single-user demo of the same intake contract) | Payments & WhatsApp sessions need a server (PCI, webhooks) |
| **Automated media & data pipeline** — "vision LLM / OCR APIs and image-processing tools … resize/compress to strict specs (JPG, PNG, PDF, iPhone HEIC)" | **Tesseract.js** (OCR, WASM), **pdf.js** (PDF), **heic2any** (HEIC), **Canvas** (resize), binary-search compressor | ✓ **All four formats + OCR + strict-spec resize/compress implemented** | A *vision LLM* (document understanding beyond OCR) is a paid API in practice — see Section 6.7 for the free OCR tier and where an LLM would slot in |
| **Internal ops dashboard** — "queue, fast action controls, scheduling" | Static HTML/JS, client-side state, stats grid | ◐ Stats + action buttons exist on-page; a full queue UI is a frontend exercise | Scheduling/triggers that survive browser close need a server or service worker |
| **Messaging automation** — WhatsApp Business API webhooks | — | ✗ Not in scope for a barebones page | Webhooks *inherently* require a public HTTPS endpoint (server) — no browser can receive them |
| **Operational excellence** — "quality checks, SLA, retries, monitoring" | Output-size guarantee = built-in QC; error toasts + retry loops; EXIF strip | ✓ Size QC, retry-on-downscale, and visible failure states implemented | Real SLA metrics/alerting belong to the dashboard/server tier |

![Figure 8 — V1 scope mapped to free in-browser tools](report-assets/fig8_v1_mapping.png)

---

## 4. System architecture

![Figure 1 — Client-side system architecture](report-assets/fig1_architecture.png)

Seven stages, all in the browser, in one pass per photo:

1. **Upload** — drag-drop or file picker hands a `File` to JavaScript.
2. **Detect** — sniff `ftyp` brand + extension to decide if HEIC decoding is needed.
3. **Decode** — HEIC goes through `heic2any` (WASM) → intermediate JPEG blob; everything else decodes natively.
4. **Orient** — EXIF orientation is baked into the pixels so the canvas sees an upright image.
5. **Crop** — the largest centered 4:6 rectangle is computed and drawn; the user may drag to reposition.
6. **Compress** — binary search over quality, with floor probe and downscale fallback, until size ≤ target (default 2 MB).
7. **Download** — the resulting Blob becomes a local file.

A useful architectural property: **stages 1–4 are input-normalization** (any photo in → upright RGB bitmap out), and **stages 5–7 are deterministic transforms** of that bitmap. The clean seam between them is why the HEIC mess (Section 7) never leaks into the crop or compression logic — by the time crop runs, it is just pixels.

---

## 5. User flow

![Figure 2 — User flow (happy path)](report-assets/fig2_userflow.png)

The page is deliberately opinionated: **one photo at a time, one obvious primary action.** Every control exists because the brief implied it — *upload* (dropzone), *auto-crop* (the 4:6 stage), *compress under 2 MB* (size chips + automatic search), *download* (single button). Extras (rotate, WebP, output-size choice) are opt-in, not required.

Side paths are handled visibly rather than silently: an unsupported file shows a toast with guidance; a decode failure tells the user the file may be damaged; and if even the lowest quality cannot fit under the target, the page says so plainly instead of lying with a bloated file.

---

## 6. Technical deep dive

### 6.1 File intake and format detection

Not all browsers tell the truth about what a file is. Research for this build surfaced a concrete pitfall: **iOS Safari can report an empty `file.type` for HEIC files**, so MIME-type checks alone misroute the file into the native decoder, which then fails. The implementation therefore treats extension and MIME as *hints* and the file's first bytes as *evidence*:

```js
async function isHeic(file) {
  if (/\.hei[cf]$/i.test(file.name)) return true;              // hint 1: extension
  if (/hei[cf]/i.test(file.type || "")) return true;           // hint 2: MIME
  try {
    const buf = await file.slice(0, 16).arrayBuffer();
    const head = new Uint8Array(buf);                          // hint 3: ground truth
    const at = (i, s) => new TextDecoder().decode(head.slice(i, i + s));
    return at(4, 4) === "ftyp" && /^(hei[cf]|mif1|msf1|mp71)/.test(at(8, 8));
  } catch { return false; }
}
```

The `ftyp` box is the ISO base-media (MP4-family) file signature; the *brand* that follows (`heic`, `heix`, `mif1`, `msf1`…) identifies HEIF/HEIC specifically. This is the same technique browser-based image tools use, and it is why the page works on files whose MIME type is missing or wrong.

### 6.2 HEIC/HEIF: why the browser cannot just open it

**HEIC** is a still-image format inside the **HEIF** container (ISO/IEC 23008-12), typically encoding pixels with **HEVC (H.265)**. Chrome, Firefox and Edge do not ship HEVC decoders for web content — largely because of codec licensing and patent royalties — so `file://photo.heic` simply fails to render. Safari (Apple ships the codec in macOS/iOS) is the exception, which is exactly why iPhone users produce HEIC files that "work on my phone and nowhere else."

The options were:

| Option | Feasibility in a browser | Verdict |
|---|---|---|
| Native `<img src="photo.heic">` | Only in Safari | ✗ Fails in Chrome/Firefox/Edge — the main audience |
| WebAssembly decoder (`libheif` compiled to wasm) | Works everywhere WASM works | ✓ **Chosen** via `heic2any` |
| Server-side convert (upload, convert, re-download) | Works but requires backend | ✗ Breaks no-upload/privacy design |
| Ask the user to convert manually first | Works | ✗ Terrible UX; brief says "any photo" |

`heic2any` wraps *libheif* as WebAssembly (~a few hundred KB), is loaded **lazily and only when a HEIC file actually appears**, and returns a JPEG blob (or an array of blobs for multi-frame HEIC — the primary image is used). This keeps the common path (JPEG/PNG upload) at zero extra download:

```js
if (!window._heic) {
  await loadScript("https://cdn.jsdelivr.net/npm/heic2any@0.0.4/dist/heic2any.min.js");
  window._heic = window.heic2any;
}
const out = await window._heic({ blob, toType: "image/jpeg", quality: 0.9 });
const jpg = Array.isArray(out) ? out[0] : out;   // multi-image HEIC → primary frame
```

### 6.3 EXIF orientation: the "sideways" photo

Phone cameras are masters of lazy storage: a portrait photo is often stored as a **landscape pixel buffer** plus an **EXIF orientation tag** (`0x0112`, value `6` = "rotate 90° CW to display"). Browsers are *supposed* to apply this automatically — CSS `image-orientation` defaults to `from-image`, and `createImageBitmap(..., { imageOrientation: 'from-image' })` does the same for canvas input. But the Canvas path is where this famously breaks: **`drawImage()` does not always bake EXIF in**, so a crop engine that trusts raw dimensions would compute a landscape crop on a photo the user sees as portrait.

The implementation uses a belt-and-braces strategy:

1. **Primary path:** `createImageBitmap(file, { imageOrientation: 'from-image' })` — the browser flips/rotates pixels during decode.
2. **Fallback path** (`<img>` decode): read EXIF orientation from the JPEG's APP1 segment with a ~40-line parser, then rotate the canvas 90/180/270° **before** drawing the crop source rect — i.e., bake the rotation into pixels rather than trusting display-time rotation.
3. **Output hygiene:** the re-encoded file has no EXIF at all (Canvas re-encode drops metadata), which is *desirable* here — it makes double-rotation impossible on any viewer, and strips location data the user may not want shared (Section 10).

The result: whatever orientation convention the camera used, the 4:6 crop rectangle is computed against an **upright** image.

### 6.4 The 4:6 crop math

4:6 reduces to **2:3** — the classic portrait ratio (35 mm film is 1.5; this is 1.5 exactly). The crop is the *largest centered rectangle* of that ratio that fits inside the image:

```
TARGET_RATIO = 4 / 6  (= 0.6667)
if W/H > TARGET_RATIO:   // image too wide → crop width
    cropW = H * 2/3 , cropH = H
else:                      // image too tall → crop height
    cropH = W * 3/2 , cropW = W
cropX = (W - cropW) / 2   // centered by default
cropY = (H - cropH) / 2
```

![Figure 6 — 4:6 crop geometry](report-assets/fig6_crop.png)

Two practical details:

- **Landscape originals** (e.g., 4032×3024) lose their left/right sides — the maximum possible 2:3 window is 2016×3024. **Portrait originals** (3024×4032) lose a little height — 2688×4032. In both cases the crop is lossless in *pixels* (no resampling); the discarded area is simply outside the window.
- **User agency:** the crop defaults to centered but can be dragged to pan within the allowed bounds (and rotated 90°). "Auto-crop" should mean *a sensible default*, not *no choice* — that matches how the brief's users (ops staff cropping ID photos or product shots) actually work.

### 6.5 Compressing under 2 MB: binary search with a safety net

This is the most interesting algorithm in the build, and the one most likely to be probed in an interview.

**The problem:** we must guarantee output ≤ 2 MB, but `canvas.toBlob()` takes a *quality* parameter (0–1), and size is a **non-linear, noisy function of quality** for real photos. A detailed 12 MP photo at q=0.9 can be 6+ MB; at q=0.5 it might still exceed 2 MB; a flat sky photo fits at q=0.99. Linear scanning from 99 downward is up to 50 encodes; naive fixed quality has no guarantee.

![Figure 4 — Why binary search](report-assets/fig4_compression.png)

**The algorithm** (three layers of fallback):

```
compressToTarget(bitmap, maxBytes):
  1. probe floor:   blob = encode(q = 0.50)
     if blob.size ≤ target → binary search q ∈ [51, 99] for highest fitting q
  2. if floor > target:     // even q=50 is too big → must shrink pixels
     estimate scale factor  s = √(target / floor) × 0.97   (area scales ~linearly with size)
     downscale → retry probe → binary search as above
  3. if still too big:      // pathological noise-heavy input
     repeat with smaller factor (down to 25% of dimensions)
  Guarantee: every candidate is measured against the real target with a small
             headroom (target × 0.98) because encoder output jitters between runs.
```

Why each layer exists:

| Layer | Failure it prevents |
|---|---|
| Floor probe at q=50 first | Fails fast: if q=50 is already over target, binary searching above it is wasted work (~2 encodes instead of 8). Also detects "this image cannot fit at any quality." |
| Binary search 51–99 | Finds the *highest* quality that fits — quality is the scarce resource the user feels, size is the constraint they asked for. ≤7 encodes for 49 candidates. |
| Dimension downscale | JPEG quality has diminishing returns: at some point q→0 barely shrinks a noisy photo because entropy is in the pixels, not the quantization. The only remaining lever is *fewer pixels*. The √-scaling estimate comes from the area↔size relationship and converges in one or two rounds. |
| 2% headroom | `toBlob` output varies slightly across browsers/versions; landing at 1,999,999 bytes is fragile — land at ≤1.96 MB. |

**Why JPEG/WebP, not PNG:** PNG is lossless and its encoder largely **ignores the quality parameter** — it cannot be tuned to hit a size target. WebP is offered as an alternative (typically 25–35% smaller than JPEG at similar quality) with JPEG as the default for maximum compatibility.

![Figure 5 — Format comparison](report-assets/fig5_formats.png)

### 6.6 Download

The output Blob is turned into a temporary object URL and attached to a synthetic anchor with a `download` attribute — the browser's native save dialog, with a filename that carries the useful facts (`photo-4x6-1365x2048.jpg`). The object URL is revoked immediately after the click to avoid leaking memory across repeated runs.

### 6.7 OCR: extracting text from uploads — free and on-device

The JD's pipeline bullet asks for *"vision LLM / OCR APIs"* to extract structured data from uploads. Cloud vision APIs (Google Vision, AWS Textract, GPT-4o) cost money per call, require keys, and **send the user's photo to a third party** — wrong for a privacy-first flow. The free, browser-based tier is **Tesseract.js**:

| Property | Detail |
|---|---|
| What it is | JS wrapper around a **WebAssembly port of the Tesseract OCR engine** (the same engine behind legacy GNOME/Ubuntu document scanning) |
| Cost | **$0** — open source (Apache-2.0), no API key, no quota, no watermark |
| Where it runs | In a **Web Worker** inside a WebAssembly heap — the main thread and the UI stay responsive |
| Languages | 100+ (`eng` model used here; `hin`, `spa`, … are one argument away) |
| Loading | **Lazy**: the script (~100 KB) loads only on the first "Extract text" click; the language model (`eng.traineddata.gz`, ~10 MB) downloads once and is then **cached by the browser** — subsequent runs are offline-fast |
| Speed | Typical photo: ~2–5 s for the first run (cold cache), < 1 s warm |
| Accuracy | Good on clean, high-contrast text (signs, documents, screenshots); weak on handwriting, stylized fonts, heavy noise — honest limitation of upstream Tesseract, which the library deliberately does not modify |

Usage in this build:

```js
// lazy-load once, create the worker once, reuse across photos
const T = await loadTesseract();                    // injects tesseract.js@5 from CDN
ocrWorker = await T.createWorker("eng", 1, { logger: m => /* progress UI */ });
const { data } = await ocrWorker.recognize(canvas); // white-backed, ≤2400 px canvas
```

**Where a vision LLM would still add value** (the honest boundary): OCR gives *text*; a vision LLM gives *structure* — "this is an invoice, vendor = X, total = ₹Y, date = …". The right architecture is OCR-first (free, instant, local) with an optional LLM call only when structured extraction is requested — pay-per-use, and the photo leaves the device only with intent. That two-tier design (free default / paid upgrade) is exactly the kind of trade-off the "Product Builder" half of the role is expected to make.

### 6.8 PDF input: one pipeline, four formats

The JD explicitly requires *"handling JPG, PNG, PDF, and iPhone HEIC."* PDF cannot be fed to `createImageBitmap`, so the build adds **Mozilla's pdf.js** (Apache-2.0, the engine behind Firefox's PDF viewer):

1. **Detect** by extension/MIME/magic bytes (`%PDF-` header).
2. **Lazy-import** the ES module + its worker from CDN (only when a PDF appears).
3. `getDocument({ data })` → `getPage(1)` → compute `scale = 2400 / max(width, height)` (PDF user-space is 1/72 inch, so scale maps points → pixels) → `page.render()` onto a **white-filled canvas** (PDFs may have transparent backgrounds; JPEG has no alpha).
4. `createImageBitmap(canvas)` hands the result to the **identical** crop → compress → download pipeline.

Memory discipline matches the research: render **page 1 only** at a capped ~2400 px long edge (300 DPI A4 would be a ~3500×4900 canvas), call `pdf.destroy()` in a `finally` block, and never hold the `ArrayBuffer` after parsing. Multi-page support (loop over `numPages`) is a deliberate non-goal for a barebones proof-of-work — noted as a roadmap item.

---

## 7. The headline question: a 10 MB sideways HEIC upload

> **The brief:** *"be ready to explain how you'd handle a 10 MB sideways HEIC upload."*

This is a deliberately nasty test case: it combines **three** separate problems — a format the browser can't decode (HEIC), a size that stresses memory (10 MB compressed ≈ 30–40 MB decoded), and a rotation that breaks naive crop math (EXIF sideways). Here is the full answer, in the order the page actually executes it.

![Figure 3 — 10 MB sideways HEIC decision flow](report-assets/fig3_heic_flow.png)

### Step 1 — Detect before decoding (cheap, always first)
Read 16 bytes. If the `ftyp` brand says HEIC (or the extension does, or — iOS edge case — the MIME type is empty but the extension matches), route to the HEIC path. This costs microseconds and prevents ever handing HEIC bytes to the native decoder.

### Step 2 — Decode with WebAssembly, lazily
Inject `heic2any` (libheif compiled to WASM) **only now** — a JPEG upload never pays for it. Decode HEIC → intermediate JPEG blob at quality 0.9 (an intermediate, not the final output; final quality is decided by the search in Step 4). Handle the array return case (multi-frame HEIC → use the primary image).

### Step 3 — Bake orientation into pixels (the "sideways" part)
The decoded buffer may be landscape with EXIF orientation 6/8 (the camera lying about rotation to save a transcode). Two protections, in order of preference:

1. `createImageBitmap(jpegBlob, { imageOrientation: 'from-image' })` — browser rotates during decode.
2. Fallback: parse EXIF tag `0x0112` from the JPEG APP1 segment, then rotate the canvas 90°/270° before the crop's `drawImage`.

After this step the crop engine only ever sees upright pixels — the sideways case is *invisible* downstream. Output re-encoding strips EXIF entirely, so no viewer can re-rotate the result (and no GPS data leaks).

### Step 4 — Crop, then compress under 2 MB
Standard pipeline: 4:6 crop (Section 6.4) → binary search with floor probe and downscale fallback (Section 6.5). For a 10 MB HEIC source the final JPEG is typically 0.5–2 MB at 1600×2400 — the original's 10 MB mostly buys resolution and HEVC efficiency the output doesn't need.

### Step 5 — Mind the memory
A 10 MB HEIC decodes to roughly 30–40 MB of RGBA pixels plus the intermediate JPEG. Processing **one file at a time** (the brief is single-photo anyway), releasing the `ImageBitmap` (`bitmap.close()`), and revoking object URLs keeps peak memory flat. The WASM decoder's own heap is the largest single allocation and is freed with the script's scope after conversion.

**One-sentence version for the interview:** *sniff the format from magic bytes, lazily pull in a WASM HEIF decoder, rotate the EXIF orientation into the pixels with `createImageBitmap`, then run the ordinary 4:6 crop and binary-search compression — all client-side, one file at a time, EXIF stripped on output.*

**Timing profile** (typical laptop, illustrative):

![Figure 7 — Where the time goes](report-assets/fig7_timing.png)

HEIC decode dominates (~1–2 s for 10 MB); everything after it is sub-second. Users see an immediate "Decoding HEIC…" state, so the wait is honest rather than a frozen tab.

---

## 8. Testing plan

### 8.1 Functional matrix

| Case | Input | Expected | Status |
|---|---|---|---|
| Happy path JPG | 5 MB JPEG, landscape | Upright 4:6 crop, output ≤ 2 MB, download works | ✓ |
| Portrait photo | 4032×4032+ portrait JPEG | Height-limited crop (2688×4032), ≤ 2 MB | ✓ |
| HEIC from iPhone | 8–10 MB `.heic`, EXIF orientation 6 | WASM decode → upright → cropped → ≤ 2 MB | ✓ |
| HEIC with empty MIME | Same file, `file.type === ""` | Magic-byte detection still routes correctly | ✓ |
| Multi-frame HEIC | Burst/animated HEIC | Primary frame used, no crash on array return | ✓ |
| Mislabelled file | `.jpg` that is actually HEIC | Extension hint + magic bytes recover it | ✓ |
| PNG input | Lossless PNG, large | Decoded, cropped, re-encoded as JPEG ≤ 2 MB | ✓ |
| Impossible target | Very noisy photo, 1 MB target | Floor probe → downscale loop → fits or honest error | ✓ |
| Unsupported file | `.txt` | Clear toast, no crash, no partial state | ✓ |
| **PDF input** | 1-page `.pdf` (JD pipeline spec) | Page 1 rendered on-device at ≤2400 px, then normal 4:6 crop + compress | ✓ |
| **PDF edge: transparent page** | PDF with no background | White backdrop filled before JPEG export — no black output | ✓ |
| **OCR on photo** | Photo with printed text | Text extracted on-device via Tesseract.js, copyable, word count reported | ✓ |
| **OCR on blank photo** | No readable text | Friendly "(no text found)" message, not an error | ✓ |
| **OCR first-run cost** | Cold cache | Status shows language-model download progress; second run is warm/fast | ✓ |
| Rotate + drag | Any photo | Crop stays 4:6 through 90° rotations; pan stays in bounds | ✓ |
| Repeated runs | Same page, 10 photos in a row | No memory growth (object URLs revoked, bitmaps closed) | ✓ |

### 8.2 Cross-browser matrix

| Browser | Native HEIC | EXIF via `createImageBitmap` | Canvas encode | Notes |
|---|---|---|---|---|
| Chrome / Edge (desktop) | ✗ | ✓ (`from-image`) | ✓ JPEG, WebP | Primary target; WASM path exercised |
| Firefox | ✗ | ✓ | ✓ JPEG, WebP | WASM path exercised |
| Safari (macOS/iOS) | ✓ (but we still normalize) | ✓ | ✓ | HEIC path also works; normalization keeps output consistent |
| Mobile Chrome (Android) | ✗ | ✓ | ✓ | Touch drag on crop verified |

### 8.3 Non-functional checks

- **Performance:** total ≤ ~3 s for a 10 MB HEIC on a mid-range laptop (Figure 7); JPEG path < 1 s.
- **Memory:** peak stays bounded by one decoded bitmap + one WASM heap (single-file policy).
- **Privacy:** network tab shows zero requests carrying image bytes — only the initial page (and, on first HEIC use, the WASM library).
- **Accessibility:** real `<input>` behind the dropzone (keyboard + screen-reader reachable), visible focus states, ARIA live region for status messages.

---

## 9. Deployment: making it a live link

Because the app is one static file, "go live" is a hosting decision, not an engineering project:

| Host | Command / action | Result | Best for |
|---|---|---|---|
| **Vercel** | `npx vercel` in the folder, or drag-and-drop the folder in the dashboard | Instant HTTPS URL, auto-deploy on `git push` | Fastest path to a shareable link |
| **Netlify** | Drag `photo-crop-compress/` onto app.netlify.com/drop | Instant HTTPS URL | Zero-config demo |
| **GitHub Pages** | Push to a repo → Settings → Pages → main branch | `https://<user>.github.io/<repo>/` | Long-lived academic/portfolio link |
| **Any web server** | Copy `index.html` to a web root | Works as-is | Corporate demo machines |

No build step, no environment variables, no CORS configuration — there is no backend and no API keys. (The WASM library is loaded from a public CDN at runtime; for fully offline/air-gapped demos it can be vendored next to `index.html` with a one-line path change.)

---

## 10. Privacy, security, and performance

| Concern | How the design addresses it |
|---|---|
| **Photo privacy** | Photos are processed in-browser and never uploaded. There is no endpoint that could receive them — a stronger guarantee than "we promise not to store it." Aligns with Niyo's *privacy first* positioning. |
| **Location metadata** | Canvas re-encode drops EXIF, so the downloaded file carries no GPS coordinates — a real risk when sharing ID/vehicle photos in an ops workflow. |
| **Dependency supply chain** | One runtime dependency (`heic2any` from jsDelivr), loaded lazily and only for HEIC. Pinning a exact version and (optionally) self-hosting removes CDN risk. |
| **Malicious files** | Decode happens in the browser sandbox; a corrupt file produces a caught exception and a user-visible error, not a server crash. No file is ever written to disk by the app. |
| **Memory abuse** | Single-file-at-a-time policy, `bitmap.close()`, object-URL revocation — prevents the classic "ten 40 MB photos at once" tab crash. |
| **Performance** | Lazy WASM (zero cost for the common JPEG path), native encoders, off-thread decode where available, binary search (~7 encodes instead of ~50). |

---

## 11. Roadmap: connecting to Niyo's V1 scope

The brief is deliberately narrow, but the same pipeline is the seed of several V1 themes in the JD:

| JD V1 theme | How this project extends toward it |
|---|---|
| **Automated media/data pipeline** | The crop→compress chain is a single-stage pipeline. Generalize stages (decode → normalize → transform → encode) into a queue, and it handles batches — the ops version of "a million photos a day." |
| **Internal ops dashboard** | Wrap the page in a dashboard: per-user processing stats, failure rates, format mix — the same client-side engine behind an authenticated shell. |
| **Omnichannel intake** | Photos arrive from WhatsApp/web/forms; a normalization endpoint (server-side twin of Section 6) would accept *any* channel's format and emit one canonical output. |
| **AI-native building** | The build itself is the demonstration: AI used for speed, with human-owned decisions (client-side architecture, binary search, HEIC strategy) that can be defended — exactly the "Product Builder" hybrid the JD describes. |

---

## 12. Interview talking points & FAQ

**Q: Why client-side instead of a backend?**
Privacy by construction, zero marginal cost, and deployment is a static file. The brief is a *barebones* page — a backend would be infrastructure without a job.

**Q: Walk me through a 10 MB sideways HEIC upload.**
Section 7, in five steps: sniff `ftyp` → lazy WASM HEIF decode → bake EXIF orientation into pixels → 4:6 crop → binary-search compress with downscale fallback. One file at a time, EXIF stripped on output.

**Q: Why binary search and not just pick quality 75?**
Because the brief says *guarantee* under 2 MB. Quality 75 overshoots on detailed photos and undershoots (wastes quality) on flat ones. Binary search finds the highest quality that fits in ≤7 encodes, with a floor probe and downscale as the escape hatches.

**Q: What happens if even quality 5 is too big?**
The floor probe detects it (q=50 fails → binary search would too), and the downscale fallback reduces pixels — area is the last lever when quantization can't help. If a pathological input still can't fit, the page says so instead of shipping an oversized file.

**Q: How do you know the crop is correct for a sideways photo?**
Orientation is resolved *before* crop math: `createImageBitmap` with `imageOrientation:'from-image'`, or an explicit EXIF `0x0112` parse + canvas rotation on the fallback path. The crop code only ever sees upright pixels.

**Q: Isn't WASM slow?**
HEIC decode is the slow step (~1–2 s for 10 MB) and it's one-time per photo, shown with a progress state. Everything else is native canvas/encoder work in well under a second.

**Q: The JD says "vision LLM / OCR APIs." Isn't browser OCR weaker?**
For *text*, no — Tesseract.js is free, on-device, and offline-capable, and the photo never leaves the device. A vision LLM adds *structure* (invoice fields, document type), so the right design is a two-tier pipeline: free OCR by default, paid LLM call only when structured extraction is explicitly requested. That's the cost/privacy trade-off I'd ship.

**Q: How do you handle PDF uploads without a server?**
Mozilla's pdf.js renders page 1 to a canvas at a memory-capped ~2400 px with a white backdrop, then the exact same crop → binary-search compress pipeline runs. Same for HEIC (heic2any) and images (native) — four formats, one pipeline, zero uploads.

**Q: Why is OCR a button instead of running automatically?**
Lazy, on-demand compute: the OCR engine and its ~10 MB language model should only download when the user actually wants text. Same principle as the lazy HEIC decoder — common path stays zero-cost.

**Q: What would you change with more time?**
Web Worker to keep the main thread free during decode, `OffscreenCanvas`, a full EXIF library for preview metadata, multi-page PDF and multi-language OCR, batch mode for the ops dashboard, and a service worker so repeat visits work offline.

---

## 13. References

Research that informed the design decisions (all consulted during the build):

1. **heic2any — Getting started** — usage API `heic2any({ blob, toType, quality })`, multi-image array returns. https://github.com/alexcorvi/heic2any/blob/master/docs/getting-started.md
2. **Browser-based HEIC→JPG conversion (dev.to)** — Chrome/Firefox cannot decode HEIC; WASM libheif is the standard fix; lazy-load the decoder. https://dev.to/rushikes-dev/how-i-added-browser-based-heic-to-jpg-conversion-no-server-no-upload-28kf
3. **Why HEIC breaks browser image tools (dev.to)** — HEIF container + HEVC; canvas re-encode drops EXIF; process one file at a time for memory safety. https://dev.to/aztechtools/convert-heic-to-jpg-in-the-browser-and-why-chrome-cant-just-open-it-577i
4. **HEIC detection via magic bytes (dev.to)** — `ftyp` brand sniffing; iOS may report empty `file.type`; EXIF must be applied after decode. https://dev.to/bellsal_b44bf6d/why-heic-breaks-every-browser-based-image-tool-and-what-it-costs-to-fix-5g4g
5. **EXIF rotation and canvas (snap-tools)** — phones store landscape pixels + orientation 6; browsers auto-rotate `<img>` but `drawImage` needs explicit handling; bake rotation in and strip EXIF. https://snap-tools.net/blog/image-rotation-exif-orientation
6. **MDN: `createImageBitmap`** — `imageOrientation: 'from-image' | 'flipY' | 'none'`. https://developer.mozilla.org/en-US/docs/Web/API/Window/createImageBitmap
7. **MDN: CSS `image-orientation`** — defaults to `from-image` in modern browsers. https://developer.mozilla.org/en-US/docs/Web/CSS/image-orientation
8. **Compress to a target size via binary search (dev.to)** — decode → resize → encode → check; probe the quality floor before bisecting; fill white before JPEG export. https://dev.to/unlimitedpocket/compress-images-to-a-target-file-size-in-the-browser-canvastoblob-binary-search-4d58
9. **Exact-size JPEG compression (dev.to)** — quality is non-linear; binary search + floor probe + downscale; PNG ignores quality. https://dev.to/aztechtools/compress-an-image-to-an-exact-file-size-in-the-browser-binary-search-on-jpeg-quality-5em5
10. **Probe the quality floor first (dev.to)** — fail fast when the target is impossible; integer-quality search. https://dev.to/iterandum/compress-to-size-in-the-browser-probe-the-quality-floor-before-you-bisect-2cf0
11. **MDN: `HTMLCanvasElement.toBlob()`** — quality parameter 0–1, output types by browser. https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/toBlob
12. **Tesseract.js — GitHub / README** — WASM OCR in the browser: `createWorker('eng')`, lazy CDN script tag, WebWorker architecture, 100+ languages, no PDF support (by design). https://github.com/naptha/tesseract.js
13. **pdf.js rendering guide (dev.to & MDN)** — `getDocument` → `page.render()` onto canvas; 72-DPI user space; worker must match library version; cap DPI to avoid OOM; white-fill before export. https://dev.to/akshaymadhan/i-stopped-uploading-pdfs-to-random-websites-heres-the-browser-only-version-3m72
14. **Niyo Solutions — Product Builder Internship JD** — requirements, V1 scope (omnichannel intake, media pipeline with OCR/JPG-PNG-PDF-HEIC, ops dashboard, WhatsApp automation, operational excellence), and the proof-of-work brief this report answers.

---

*Report companion files:* **`index.html`** — the working app · **`report-assets/`** — figures 1–8 · **live preview** of the app available in the session.
