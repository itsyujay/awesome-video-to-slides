# Awesome Video to Slides [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Recovering the slides shown in a recorded talk, and generating a new deck from
video content.

These are different jobs:

- **Original-slide recovery** keeps frames or reconstructs content already
  visible in a lecture, webinar, or screen recording.
- **AI deck generation** summarizes a transcript or video into a newly designed
  presentation. It does not recover the original deck.

The distinction matters when comparing fidelity, editability, privacy, and
output quality.

> **Maintainer disclosure:** the list maintainer also maintains Video2Any and
> video-slide-extractor, both listed below and both marked **Maintainer
> project**. They follow the same inclusion rules as every other entry. There
> are no paid placements and no affiliate links.

## Contents

- [How to read the tables](#how-to-read-the-tables)
- [Original-slide recovery](#original-slide-recovery)
- [AI deck generation](#ai-deck-generation)
- [Open-source slide extraction](#open-source-slide-extraction)
- [Pipeline building blocks](#pipeline-building-blocks)
- [Research and datasets](#research-and-datasets)
- [Guides and evidence](#guides-and-evidence)

## How to read the tables

**Processing** reports the product's documented behavior, not an independent
privacy audit. `Not stated` is used when the official source is unclear.

**Editability** describes the evidence available: an image-based slide, an OCR
text layer over an image, separate rebuilt objects, or a newly generated deck. A vendor saying “editable
PPTX” is not treated as proof of native PowerPoint objects.

**Verified** means the linked first-party page was reachable and supported the
row on that date. It is not a product endorsement or benchmark result.

The machine-readable subset is available in
[`data/video-tools.json`](data/video-tools.json). Verification method and source
notes are linked under Guides and evidence.

## Original-slide recovery

Use these when the video already contains slides or mostly static shared-screen
content and you want to recover those visuals.

Rows are grouped by where the work happens — tools that can process a local
video inside the browser first, then those that upload it or do not say —
because that is the difference a reader cannot undo later. Within each group
rows are alphabetical. Grouping is not a ranking: a server workflow is the
right answer for anyone converting from a phone or a Chromebook.

| Tool                                                                                                                            | Input                                                                                          | Output                                                                                                           | Processing                                                                                                                                                                                    | Editability evidence                                                                                                                                                                            | Verified   |
| ------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| [MagicSlides — Direct mode](https://www.magicslides.app/tools/video-to-ppt)                                                     | Local MP4, MOV, AVI, or WebM                                                                   | PPTX                                                                                                             | Browser for MP4, MOV, and WebM; other formats, including AVI, are processed on the vendor's server and deleted after conversion                                                               | Vendor says editable; object structure not stated                                                                                                                                               | 2026-12-16 |
| [Video to Slides](https://videotoslides.org/)                                                                                   | Local MP4, MOV, WebM, or MKV; YouTube URL                                                      | PPTX, PDF, or images                                                                                             | Mixed: fixed-interval capture runs in the browser; AI slide detection and YouTube links are processed online                                                                                  | Image-based PPTX from interval capture; vendor describes OCR-rebuilt text and shapes in the paid editable export                                                                                | 2026-12-16 |
| [Video to Slides — Chrome extension](https://chromewebstore.google.com/detail/video-to-slides/nldgdhfmnpbmdpaobpgaplhdgojdgllh) | Video playing in a browser tab, captured page by page on a click                               | PDF, images, or web page                                                                                         | Browser extension; listing says slides stay on the computer, and an optional AI chat sends the question and current page to Google. The store disclosure now lists data the extension handles | Image slides                                                                                                                                                                                    | 2026-12-16 |
| [Video2Any](https://video2any.com/) **Maintainer project**                                                                      | Local video, screen recording, or a video open in the browser via the extension; no URL import | PPTX, PDF, images, HTML, notes (Word, Markdown, or PDF), mind map, transcript (TXT or SRT), audio, or Anki cards | Browser for slide extraction; the fully editable export uploads the selected pages; notes and transcripts send the audio and page images to a server                                          | Fully editable PPTX: text, pictures, icons, and shapes as separate objects, and common charts as PowerPoint charts (paid); free export with editable text boxes; image-only PPTX also available | 2026-12-25 |
| [Video2PPT](https://video2ppt.com/)                                                                                             | Local video, online video link, or screen recording                                            | PPTX, Google Slides, PDF, HTML, or DOCX transcript                                                               | Product claims local/no-upload paths; privacy policy carves out optional online features whose content leaves the device, retained only as long as needed, so behavior is mode-dependent      | Vendor says text, shapes, and layouts are editable                                                                                                                                              | 2026-12-16 |
| [CopySlides](https://copyslides.com/video-to-slides)                                                                            | Local MP4, MOV, AVI, MKV, or WebM                                                              | PPTX or Google Slides                                                                                            | Online workflow; paid desktop conversion is also advertised                                                                                                                                   | Vendor says text boxes and layouts are reconstructed as editable objects                                                                                                                        | 2026-12-16 |
| [SlideStream AI](https://slidestream.ai/)                                                                                       | Not stated                                                                                     | Downloadable deck; Google Drive/share link                                                                       | Not stated                                                                                                                                                                                    | Searchable OCR text is documented; deck structure not stated                                                                                                                                    | 2026-12-16 |
| [SyncSlide](https://syncslide.com/)                                                                                             | Local MP4, AVI, MOV, MKV, WebM, or FLV; screen recording                                       | PPTX, PDF, Google Slides, or narrated MP4                                                                        | Server; privacy page says uploaded videos are kept 1 day and created files 30 days                                                                                                            | Image-faithful visuals with editable speaker notes; native-object reconstruction is not stated                                                                                                  | 2026-12-16 |

## AI deck generation

Use these when you want a summary or redesigned presentation derived from a
video. Output may omit, rewrite, or reorganize the original visual content.

| Tool                                                                         | Input                                             | Output                            | Processing                                                                                             | Editability evidence                                           | Verified   |
| ---------------------------------------------------------------------------- | ------------------------------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------- | ---------- |
| MagicSlides — AI mode (same page, linked above)                              | Video upload; separate converter for online video | PPTX                              | Mixed; depends on input and mode                                                                       | AI-generated deck; vendor says editable PPTX                   | 2026-12-16 |
| [Presentations.AI](https://www.presentations.ai/tools/url-to-ppt)            | Public URL, including YouTube                     | PPTX, PDF, PNG/JPG, or share link | Not stated on the converter page                                                                       | AI-generated deck; vendor says native editable PPTX            | 2026-12-16 |
| [SlideSpeak](https://slidespeak.co/free-tools/convert-youtube-to-powerpoint) | Public YouTube URL                                | PPTX, PPT, or Google Slides       | Server; tool page says immediate removal, while general privacy policy gives uploads a 180-day default | Transcript-derived AI deck; vendor says editable               | 2026-12-16 |
| [SlidesPilot](https://www.slidespilot.com/youtube-to-ppt)                    | Public YouTube URL                                | PPTX, Google Slides, PDF, or PNG  | Not stated on the converter page                                                                       | AI-generated deck with block editor; vendor says editable PPTX | 2026-12-16 |

## Open-source slide extraction

Projects whose documented purpose directly includes extracting presentation
slides from video:

Projects that have stopped receiving commits are listed separately in
[docs/unmaintained.md](https://github.com/itsyujay/awesome-video-to-slides/blob/main/docs/unmaintained.md).

- [video-slide-extractor](https://github.com/itsyujay/video-slide-extractor) - **Maintainer project.** Dependency-free JavaScript detector for browser or
  Node pipelines, and a CLI (`npx video-slide-extractor talk.mp4`) that writes
  one image per detected slide, shelling out to FFmpeg to decode and to
  recapture at source resolution. Images, not PPTX/PDF. MIT; last repository
  push 2026-09-06. Verified 2026-12-16.
- [video-to-slides](https://github.com/PeterPanSwift/video-to-slides) - Python
  script for a local file or a `yt-dlp` URL that skips frames showing a speaker,
  keeps the finished state of builds, and writes PNG, PDF, and image-based PPTX
  with a timestamp index. MIT; last repository push 2026-08-22. Verified
  2026-12-16.
- [video2ppt](https://github.com/Wangxs404/video2ppt) - Python tool that turns
  local videos, online videos, and screen recordings into slides. MIT; last
  repository push 2026-10-26. Verified 2026-12-16.
- [video2slides](https://github.com/sumerene/video2slides) - Skill for AI agents,
  with Python scripts that crop the slide area out of a recording, keep the last
  step of a build, and write a PDF handout plus one image per slide; the agent
  reviews the pages. MIT; last repository push 2026-12-16. Verified 2026-12-16.
- [video_to_slides](https://github.com/alhassanradwan/video_to_slides) - Python
  app with a local web page that masks a webcam tile or crops the Microsoft
  Teams sidebar before detecting slides, and writes a PDF. MIT; last repository
  push 2026-08-15. Verified 2026-12-16.

## Pipeline building blocks

These are established components for building a converter, not turnkey
video-to-slides products.

### Decode, sample, and detect

- [FFmpeg](https://ffmpeg.org/documentation.html) - Decode videos, sample or
  filter frames, and export images.
- [OpenCV](https://docs.opencv.org/) - Frame differencing, masking, feature
  matching, perspective correction, and image preprocessing.
- [MoviePy](https://zulko.github.io/moviepy/) - Python video reading, cutting,
  sampling, and automation.
- [PySceneDetect](https://www.scenedetect.com/docs/) - Python/CLI shot and
  transition detection; useful as a baseline, though presentation builds often
  need slide-specific deduplication.

### OCR, transcription, and export

- [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) - OCR toolkit that turns
  slide images into text with coordinates, Markdown, or JSON; its PP-OCR models
  can run on a CPU. Apache-2.0.
- [PptxGenJS](https://gitbrent.github.io/PptxGenJS/) - Generate PPTX files from
  JavaScript in Node or a browser.
- [python-pptx](https://python-pptx.readthedocs.io/) - Create and update PPTX
  files from Python.
- [Tesseract](https://github.com/tesseract-ocr/tesseract) and
  [Tesseract.js](https://github.com/naptha/tesseract.js) - OCR engines for
  extracting text from captured slide images.
- [Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) - Vision-language model
  that reads many page images in one request, so a whole captured deck can be
  parsed together; the documented setup uses an NVIDIA GPU. MIT.
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - Local speech-to-text
  component for transcripts or timestamped speaker notes.

Pipeline links above were checked against official documentation or source
repositories on 2026-12-16 (PaddleOCR and Unlimited-OCR on 2026-12-25), except
the OpenCV documentation, which refused the automated check and was last checked on
2026-07-15.

## Research and datasets

- [MaViLS](https://github.com/andererka/MaViLS) - Benchmark dataset and a
  multimodal (speech, OCR, and visual features) baseline algorithm for aligning
  video frames to their slides, released with an accompanying paper. Apache-2.0;
  last repository push 2026-09-16. Verified 2026-12-16.

## Guides and evidence

- [How to convert a lecture video to slides](https://github.com/itsyujay/awesome-video-to-slides/blob/main/guides/lecture-video-to-slides.md) - A decision-oriented workflow for recovery, OCR, notes, and export.
- [Verification notes](https://github.com/itsyujay/awesome-video-to-slides/blob/main/docs/verification-notes.md) - Definitions, source log, and known evidence limits for the comparison tables.
- [How to extract slides from a video in JavaScript](https://github.com/itsyujay/video-slide-extractor/blob/master/docs/extract-slides-from-video.md)
- [Frame differencing vs AI for slide extraction](https://github.com/itsyujay/video-slide-extractor/blob/master/docs/frame-differencing-vs-ai.md)

## Contributing

Corrections and additions are welcome. Every core tool submission must include
first-party evidence for its input, output, processing, and editability fields,
plus a verification date. See [CONTRIBUTING.md](CONTRIBUTING.md).

