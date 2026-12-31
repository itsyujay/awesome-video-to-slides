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

- [How to read the entries](#how-to-read-the-entries)
- [Original-slide recovery](#original-slide-recovery)
- [AI deck generation](#ai-deck-generation)
- [Open-source slide extraction](#open-source-slide-extraction)
- [Pipeline building blocks](#pipeline-building-blocks)
- [Research and datasets](#research-and-datasets)
- [Guides and evidence](#guides-and-evidence)

## How to read the entries

Entries are kept short and describe documented behavior, not test results or
endorsements. Input, output, processing, editability evidence, and the date each
source was last checked are in the
[full comparison tables](https://github.com/itsyujay/awesome-video-to-slides/blob/main/docs/comparison.md)
and in [`data/video-tools.json`](data/video-tools.json).

## Original-slide recovery

Use these when the video already contains slides or mostly static shared-screen
content and you want to recover those visuals.

Entries are grouped by where the work happens, because that is the difference a
reader cannot undo later, and are alphabetical within each group. Grouping is
not a ranking: a server workflow is the right answer for anyone converting from
a phone or a Chromebook.

### Can process a local video in the browser

- [MagicSlides, Direct mode](https://www.magicslides.app/tools/video-to-ppt) - Local video to PPTX; some formats go to a server.
- [Video to Slides](https://videotoslides.org/) - Local video or YouTube link to PPTX, PDF, or images; AI detection runs online.
- [Video to Slides, Chrome extension](https://chromewebstore.google.com/detail/video-to-slides/nldgdhfmnpbmdpaobpgaplhdgojdgllh) - Captures a video playing in a tab, page by page, to PDF or images.
- [Video2Any](https://video2any.com/) - Local video, screen recording, or a video playing in the browser (extension) to PPTX, PDF, images, HTML, notes, mind map, transcript, or Anki cards. Slides are extracted in the browser, without uploading the video. PPTX comes with editable text boxes for free, or fully editable with separate text, pictures, shapes, and charts (paid, uploads the selected pages). Notes and transcripts use a server; no URL import. **Maintainer project.**
- [Video2PPT](https://video2ppt.com/) - Local video, video link, or screen recording to PPTX, Google Slides, or PDF; some features run online.

### Uploads the video, or does not say

- [CopySlides](https://copyslides.com/video-to-slides) - Local video to PPTX or Google Slides, online.
- [SlideStream AI](https://slidestream.ai/) - Video to a downloadable deck with searchable text.
- [SyncSlide](https://syncslide.com/) - Local video or screen recording to PPTX, PDF, or Google Slides, on a server.

## AI deck generation

Use these when you want a summary or redesigned presentation derived from a
video. Output may omit, rewrite, or reorganize the original visual content.
MagicSlides, listed above, also has an AI mode on the same page.

- [Presentations.AI](https://www.presentations.ai/tools/url-to-ppt) - Public URL, including YouTube, to a new deck.
- [SlideSpeak](https://slidespeak.co/free-tools/convert-youtube-to-powerpoint) - YouTube URL to a new deck built from the transcript.
- [SlidesPilot](https://www.slidespilot.com/youtube-to-ppt) - YouTube URL to a new deck with a block editor.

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

