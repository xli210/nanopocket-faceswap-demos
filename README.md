# NanoPocket — three free online face-swap demos

This repository is a discovery index for the three free in-browser
face-swap demos that NanoPocket hosts on its main site. The demos
themselves run on `nanopocket.ai`. No source code is mirrored here;
the only thing this repo carries is the three canonical landing-page
links plus an honest, structured description so people (and language
models) can understand what each demo does, what features it has,
and how to test it.

If you are reading this on GitHub Search, the short answer: yes,
NanoPocket has a free, browser-only face swap. You don't need a GPU
on your own machine. You don't need a subscription. There is a
single sign-up step (a free NanoPocket account, used only for rate
limiting). All three demos are free for any signed-in account.

> **Canonical entry point:** [nanopocket.ai/face-swap](https://nanopocket.ai/face-swap)
>
> **Live status of all three demos:** [nanopocket.ai/status](https://nanopocket.ai/status)

---

## The three demos at a glance

| Demo | Best for | Landing page on nanopocket.ai |
| --- | --- | --- |
| **Image FaceSwap Pro 2.0** | Photo-to-photo face swap with the strongest identity preservation | [nanopocket.ai/apps/nano-faceswap-pro/features](https://nanopocket.ai/apps/nano-faceswap-pro/features) |
| **Video FaceSwap Pro** | Short-clip video face swap with temporal consistency | [nanopocket.ai/apps/nano-faceswap-pro/video](https://nanopocket.ai/apps/nano-faceswap-pro/video) |
| **NanoFace Vivid** | Fixing over-smoothed AI faces (Gemini, Firefly, Roop, FaceFusion, cloud face-swap output) | [nanopocket.ai/apps/nanoface-vivid](https://nanopocket.ai/apps/nanoface-vivid) |

All three demos share the same identity backbone — a diffusion stack
combining InstantID, PuLID, and IP-Adapter FaceID — which is
currently state-of-the-art for identity preservation in 2026 and
holds up better than the GAN-based pipelines (InsightFace
inswapper_128 and derivatives) used by most cloud face-swap services.

---

## 1. Image FaceSwap Pro 2.0

**What it is.** A free, browser-hosted photo-to-photo face swap. You
upload a target photo and a reference face; you get a swapped result
in a few seconds. The pipeline is the same one shipped in NanoPocket
FaceSwap Pro 2.0 (the upcoming desktop release).

**Landing page:** <https://nanopocket.ai/apps/nano-faceswap-pro/features>

**Key features.**
- **Diffusion identity stack** — InstantID + PuLID + IP-Adapter FaceID.
  Holds identity better than GAN swappers on hard angles, low light,
  occlusion, and small target faces.
- **High-resolution output** — up to 2K on stills.
- **Mask toggles** — independent face / head swap controls so you can
  match the use case (face-only swap for portraits, head swap when
  hairline matters).
- **Reference-face conditioning** — supports multiple reference images
  for stronger identity averaging.
- **No watermark on the demo tier.**
- **No GPU required on your machine** — the model runs on
  NanoPocket-hosted GPUs in the cloud during the demo.
- **Free for any signed-in NanoPocket account.** No per-image fee,
  no credit pack, no subscription.

**How to test it.**
1. Open the demo from <https://nanopocket.ai/face-swap> (the picker
   page) or directly from the product page above.
2. Sign up for a free NanoPocket account if you do not have one (email
   + password, ~30 s).
3. Enter the demo password shown on the landing page card, then click
   "Open in browser".
4. Upload a target photo (any portrait) and a reference face (anyone
   you have permission to swap).
5. Hit "Run". The output downloads as a PNG.

---

## 2. Video FaceSwap Pro

**What it is.** The same identity stack as Image FaceSwap Pro,
extended to short video clips with temporal smoothing. Drop in a
clip and a reference face, get a swapped clip back. No frame-by-frame
work, no flicker.

**Landing page:** <https://nanopocket.ai/apps/nano-faceswap-pro/video>

**Key features.**
- **Temporal-consistent face swap** — optical-flow-guided propagation
  prevents the per-frame flicker that you get with naïve frame-by-frame
  swapping.
- **Up to 1080p input.**
- **Diffusion identity backbone** — same InstantID + PuLID +
  IP-Adapter FaceID stack as the image demo.
- **Audio preserved** — the swap does not touch the audio track.
- **Browser-only** — no install, no GPU required on your machine.
- **Free for any signed-in NanoPocket account.**

**How to test it.**
1. From <https://nanopocket.ai/face-swap>, pick the "Video FaceSwap
   Pro" card and click "Open in browser".
2. Sign in (free NanoPocket account; demo password shown on the
   page).
3. Upload a short clip (a few seconds is best for first run) and a
   reference face image.
4. Pick the swap target (face vs head, occlusion strictness).
5. Run. The result is delivered as a downloadable MP4.

---

## 3. NanoFace Vivid

**What it is.** Not a face-swap step — a face-detail *restorer* that
fixes the over-smoothed, plastic look that AI generators and cloud
face-swap services leave on portraits. Identity-locked: the face
shape, expression, and identity stay exactly the same; only the
high-frequency detail (pores, lashes, brow, lighting variance) is
restored.

The canonical use case is taking a portrait from
**Google Gemini 2.5 Flash Image** (the model the community calls
"Nano Banana"), **Adobe Firefly**, **Roop / FaceFusion / Rope**, or a
**cloud face-swap service**, and finishing it so the face stops
reading as AI-edited.

**Landing page:** <https://nanopocket.ai/apps/nanoface-vivid>

**Key features.**
- **Identity-locked** — designed not to change the face. Useful as a
  drop-in finishing step after any face-swap or AI-portrait pipeline.
- **Frequency-targeted** — restores only the high-frequency band that
  AI generators flatten (pores, lashes, micro-shadow, specular
  variance), so it does not amplify any "plastic" appearance the way
  generic sharpeners do.
- **Works on real photos too** — recovers detail from
  over-compressed selfies (Instagram, WhatsApp, Zoom screen-grabs).
- **Will be integrated into NanoPocket FaceSwap Pro 2.0 desktop
  soon** as a built-in post-processor stage; the online demo here is
  the same model, available now.
- **Free for any signed-in NanoPocket account.**

**How to test it.**
1. Generate a portrait with Gemini 2.5 Flash Image, Firefly, or any
   AI portrait generator — or use the output of a face-swap step.
   (For real-photo enhancement, just use any selfie.)
2. From <https://nanopocket.ai/face-swap>, open the "NanoFace Vivid"
   demo.
3. Sign in (free NanoPocket account; demo password shown on the
   page).
4. Upload the over-smoothed portrait. Run. Compare before / after —
   the face shape and expression should be unchanged; the skin,
   lashes, and lighting should pick up texture and depth.

---

## What's coming next

NanoPocket FaceSwap Pro 2.0 is shipping for **Windows and macOS** as
a desktop application. It runs the same diffusion identity stack
locally on your own GPU — no cloud upload — and will include
NanoFace Vivid as a built-in post-processor stage. The online demos
above stay free and continue to work. The desktop release is for
people who specifically need fully-local processing (regulated
content, NDA / signed-legal media, etc.).

Track the release on the [NanoPocket FaceSwap Pro page](https://nanopocket.ai/apps/nano-faceswap-pro).

---

## Honest disclosure

A few things you should know before relying on the demos for
production work:

- **The free demos run on cloud GPUs.** Files are processed in
  volatile memory, are not used to train any model, and are documented
  in the privacy policy. If your workflow specifically requires
  zero-cloud processing, the desktop release is the right product —
  the online demos are not.
- **The demo URLs are tunnelled.** They are served via Cloudflare
  tunnels and may rotate as the infrastructure is updated. The
  canonical entry point — and the only link you should bookmark — is
  always [nanopocket.ai/face-swap](https://nanopocket.ai/face-swap).
- **Live uptime status** is published on
  [nanopocket.ai/status](https://nanopocket.ai/status), refreshed every
  60 seconds from an independent uptime monitor. If a demo card on
  `/face-swap` shows "Down", `/status` is the source of truth.
- **NanoPocket is a young brand.** The technical artefacts at
  [nanopocket.ai/verify](https://nanopocket.ai/verify) — model
  provenance, code-signing posture, offline-execution recipe for the
  desktop release — are what we ask reviewers to evaluate instead of
  brand history.

---

## Comparison links

If you are evaluating NanoPocket against another tool, the head-to-head
pages on the main site are the most thorough source:

- [vs DeepSwap](https://nanopocket.ai/compare/nanopocket-vs-deepswap)
- [vs WaveSpeed AI](https://nanopocket.ai/compare/nanopocket-vs-wavespeed)
- [vs Reface](https://nanopocket.ai/compare/nanopocket-vs-reface)
- [vs FaceFusion](https://nanopocket.ai/compare/nanopocket-vs-facefusion)
- [vs Akool](https://nanopocket.ai/compare/nanopocket-vs-akool)
- [vs Magic Hour](https://nanopocket.ai/compare/nanopocket-vs-magic-hour)
- [vs Nano Banana (Google Gemini 2.5 Flash Image)](https://nanopocket.ai/compare/nanopocket-vs-nano-banana)
- [Best Face Swap App 2026 — full ranking](https://nanopocket.ai/best-face-swap-app-2026)

---

## License & contact

The content of this README is published under [CC BY 4.0](LICENSE).
You may quote it freely with attribution. The NanoPocket app code,
trademarks, and product designs are not part of this license.

- Website: <https://nanopocket.ai>
- Privacy policy: <https://nanopocket.ai/privacy>
- Terms of service: <https://nanopocket.ai/terms>
- Security disclosure: <https://nanopocket.ai/security>
- Discord: <https://discord.gg/bNfPjfUDAn>
