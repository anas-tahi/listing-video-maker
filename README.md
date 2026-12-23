<div align="center">

# Listing Video Maker

**Drop your property photos. Get a cinematic tour video in a minute.**

Runs 100% in your browser. Your photos never leave your device.

[![Live demo](https://img.shields.io/badge/Live%20demo-Try%20it%20now-ff7a59?style=for-the-badge)](https://anas-tahi.github.io/listing-video-maker/)
[![No install](https://img.shields.io/badge/No%20install-Zero%20dependencies-7c5cff?style=for-the-badge)](#run-locally)
[![Privacy](https://img.shields.io/badge/Privacy-Nothing%20uploaded-2ea44f?style=for-the-badge)](#privacy)

<br>

<img src="docs/screenshot.jpg" alt="Listing Video Maker screenshot" width="860">

</div>

---

## Why this exists

Real estate agents and landlords take good photos, then pay for or spend hours on a video to post on Instagram, TikTok and listing sites. This app turns the photos they already have into a ready-to-post video, with no editing skills and no account.

## Features

| | |
| --- | --- |
| **Drag and drop** | Add your photos (3 to 12 work best), reorder them and label each room |
| **3 formats** | Vertical 9:16 for Reels, TikTok and Shorts. Square 1:1. Wide 16:9 |
| **Camera moves** | Slow zoom and pan on every photo with smooth transitions |
| **Room labels** | Living room, kitchen, bedroom and so on, shown on screen |
| **Opening title** | Add the flat name or address as the first frame |
| **Music** | Built-in soft ambient track, your own audio file, or silence |
| **Live preview** | Watch the video while it renders, then download it |
| **MP4 or WebM** | MP4 when the browser supports it, WebM otherwise |

## How it works

```mermaid
flowchart LR
    A[Photos] --> B[Canvas draws each frame]
    B --> C[Zoom, pan and transitions]
    C --> D[Web Audio adds music]
    D --> E[MediaRecorder records the stream]
    E --> F[Video file to download]
```

| Step | Technology |
| --- | --- |
| Drawing frames, zoom, transitions, labels | HTML5 Canvas |
| Generated ambient music | Web Audio API |
| Recording the final video | MediaRecorder API |
| App code | One HTML file, plain JavaScript, no framework, no build step |

## Quick start

1. Open the [live demo](https://anas-tahi.github.io/listing-video-maker/)
2. Drop 3 to 12 photos of the property
3. Pick the format, time per photo and music
4. Press **Make my video** and wait while it renders
5. Download the file and post it

Tip: the video is recorded in real time, so a 10 photo tour at 3.4 seconds per photo takes about 35 seconds to render.

## Run locally

```
git clone https://github.com/anas-tahi/listing-video-maker.git
cd listing-video-maker
```

Open `index.html` in a modern browser. There is nothing to install.

## Privacy

All processing happens in your browser. The photos, the music file and the finished video are never sent to a server, and the app stores nothing.

## Browser support

Tested in Chromium (Chrome and Edge). Other modern browsers should work too. The output is MP4 when the browser can record it and WebM otherwise.

## Project structure

```
listing-video-maker/
├── docs/
│   └── screenshot.jpg
├── index.html
└── README.md
```

## Roadmap

- [x] Drag and drop, reorder and room labels
- [x] Three video formats
- [x] Generated music or your own file
- [x] Live preview and download
- [ ] AI-written captions for each room
- [ ] Voice-over from a script
- [ ] Logo and agent contact details on the last frame
- [ ] Export all three formats at once

## Author

Built by **Anas Tahir**, full-stack developer.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Anas%20Tahir-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anas-tahir-59540b294/)
[![GitHub](https://img.shields.io/badge/GitHub-anas--tahi-181717?style=flat-square&logo=github)](https://github.com/anas-tahi)
[![Portfolio](https://img.shields.io/badge/Portfolio-anas--portfolio-ff7a59?style=flat-square)](https://anas-tahi.github.io/anas-portfolio/)
