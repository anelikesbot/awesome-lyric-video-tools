# Awesome Lyric Video Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated, practical directory of tools, open-source engines, vocal-alignment pipelines, and utilities for creating lyric videos in 2026 — covering browser-based studios, open-source typography engines, desktop editors, church/worship projection tools, and LRC/BPM/key utilities.

> **Editorial note:** Entries list real pricing models, free-tier limits, and rendering trade-offs (local vs. cloud) so musicians, editors, and church volunteers can pick the right tool before spending an hour syncing a track.

## Contents

- [Quick Comparison: Web & SaaS Makers](#quick-comparison-web--saas-makers)
- [Browser-Based Lyric Video Makers](#browser-based-lyric-video-makers)
- [Open-Source & Self-Hosted Engines](#open-source--self-hosted-engines)
- [Desktop Video & Motion Editors](#desktop-video--motion-editors)
- [Church & Worship Lyric Video Tools](#church--worship-lyric-video-tools)
- [Vocal Separation & Forced Alignment](#vocal-separation--forced-alignment)
- [Audio, LRC, BPM & Key Utilities](#audio-lrc-bpm--key-utilities)
- [Guides & Reference Specs](#guides--reference-specs)
- [Contributing](#contributing)

---

## Quick Comparison: Web & SaaS Makers

| Tool | Rendering | Sync Method | Free Tier Trade-off | Paid Model |
| --- | --- | --- | --- | --- |
| [MotionLyric](https://motionlyric.com) | Browser-local (WebCodecs) | Tap, LRC, or AI forced align (EN/FR/DE/ES) | Small corner watermark; 2 free auto-syncs on sign-in | $4.99/song pass (no sub) or $9.99/mo ($79/yr) |
| [LyricTime](https://lyrictime.com) | Browser-local | AI alignment (minute credits) | Alignment requires credits; paid credits unlock clean export | ~$3 per 30 min alignment |
| [makelyricvideo](https://makelyricvideo.com) | Cloud | AI transcription + alignment | 720p with watermark | ~$29 one-time per 1080p clean video |
| [Rotor](https://rotorvideos.com) | Cloud | Template sync + stock visualizers | Preview only; pay to export | Per-credit or monthly subscription |
| [DistroKid Vizy](https://distrokid.com) | Cloud | Distributor-integrated sync | Requires DistroKid account | ~$5–$9 per video |
| [JIZURA](https://github.com/852wa/JIZURA) | Local desktop / web | Manual timing (no built-in AI) | 100% free, MIT open source, no watermark | $0 |
| [WorshipVid](https://worshipvid.com) | Desktop | Whisper auto-sync | Limited trial | ~$14.99/mo or ~$129/yr |

---

## Browser-Based Lyric Video Makers

- [MotionLyric](https://motionlyric.com) — Browser-local lyric video maker using WebCodecs (720p/1080p, 16:9 and 9:16). No login required for tap-to-sync, LRC import, or 14 beat-synced styles (8 kinetic + 6 quiet zero-flash styles); optional GPU forced alignment for English, French, German, and Spanish vocals with confidence flags. Free with corner mark, $4.99 single-song pass, or $9.99/mo Creator.
- [LyricTime](https://lyrictime.com) — Web-based lyric video tool exporting MP4 directly in the browser, with pay-as-you-go alignment minutes rather than a monthly subscription.
- [makelyricvideo](https://makelyricvideo.com) — Cloud lyric video generator with automatic AI transcription and timing; free 720p watermarked tier and one-time 1080p unlock per video.
- [Rotor Videos](https://rotorvideos.com) — Cloud music and lyric video creator combining lyric overlays with curated stock video clips and audio-reactive visualizers.
- [Specterr](https://specterr.com) — Online audio visualizer and lyric video maker with spectrum waveforms, particle backgrounds, and cloud rendering.
- [Kapwing](https://www.kapwing.com/tools/lyric-video-maker) — General collaborative online video editor with auto-subtitles, waveform overlays, and timeline controls.
- [VEED.io](https://www.veed.io/tools/lyric-video-maker) — Browser video editor with speech-to-text captions, custom fonts, and social aspect-ratio presets.

---

## Open-Source & Self-Hosted Engines

- [JIZURA](https://github.com/852wa/JIZURA) — MIT-licensed kinetic typography engine inspired by Japanese lyric MVs (文字PV), featuring rich typographic layouts, 4K output, and zero watermarks. Manual timing by design.
- [LyricVideoMaker](https://github.com/mrkmg/LyricVideoMaker) — Open-source Electron + React desktop app combining Whisper subtitle alignment with audio-reactive visuals and plugins.
- [FIZX](https://github.com/AmMoPy/FIZX) — Self-contained browser sync tool that bundles audio, timed lyrics, and animated presets into a single portable HTML file.
- [tuidra-musicvideo-maker](https://github.com/tuidra/tuidra-musicvideo-maker) — Python tool pairing Whisper vocal alignment with real-time GLSL shader backgrounds (`wgpu-shadertoy`).
- [Remotion](https://www.remotion.dev/) — React-based programmatic video framework widely used to build custom data-driven or beat-synced typography renders in code.
- [Motion Canvas](https://motioncanvas.io/) — TypeScript procedural animation engine with a real-time browser preview editor and audio-track sync support.

---

## Desktop Video & Motion Editors

- [DaVinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve) — Professional NLE with Fusion node-based kinetic typography; generous free desktop version (no watermark) and full 4K support.
- [CapCut Desktop](https://www.capcut.com/) — Fast timeline editor with auto-captions and text animation presets popular for 9:16 TikTok/Reels lyric edits.
- [Adobe After Effects](https://www.adobe.com/products/aftereffects.html) — Industry standard for hand-keyframed kinetic typography, text animators, and custom motion-design lyric videos.
- [Aegisub](https://aegisub.org/) — Classic open-source ASS/SSA subtitle timing and karaoke-effect editor, often paired with FFmpeg to burn styled karaoke lyrics into video.
- [Orkas VideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) — MIT-licensed CLI and MCP toolkit for editing motion graphics, captions and music in local MP4 renders. Use an editable timeline to set lyric timings. The core editing and render tools are free without a media account; optional generation uses separately billed provider accounts.


---

## Church & Worship Lyric Video Tools

- [MotionLyric Quiet Styles](https://motionlyric.com/church-lyric-video-maker) — Six zero-flashing, high-contrast widescreen styles (*Plain*, *Plain Light*, *Dawn*, *Hymnal*, *Candlelight*, *Mist*) exporting standard 16:9 1080p MP4s for ProPresenter, EasyWorship, PowerPoint, and OBS — built to work with your church's own choir/acoustic recordings and hymns.
- [CCLI SongSelect Lyric Videos](https://songselect.ccli.com/) — Pre-made, pre-licensed worship lyric videos tied directly to CCLI church licensing catalogs.
- [WorshipVid](https://worshipvid.com) — Dedicated desktop worship lyric video tool using Whisper alignment (~$129/yr).
- [OpenLP](https://openlp.org/) — Free, open-source live worship presentation software for projecting lyrics, scriptures, and backing media.
- [ProPresenter](https://renewedvision.com/propresenter/) — Widely used church live-production and lyric projection suite (accepts 16:9 H.264 MP4 lyric videos seamlessly).

---

## Vocal Separation & Forced Alignment

Forced alignment matches **known lyrics** to a vocal track, avoiding the misheard words common in generic speech-to-text auto-captions on singing voices.

- [Demucs (htdemucs)](https://github.com/facebookresearch/demucs) — Hybrid Transformer source separation model commonly used to isolate a clean vocal stem before lyric alignment.
- [torchaudio Forced Alignment (wav2vec2 / MMS)](https://pytorch.org/audio/stable/tutorials/forced_alignment_tutorial.html) — CTC forced-alignment pipelines for accurate word- and line-level lyric timestamps across multiple languages.
- [WhisperX](https://github.com/m-bain/whisperX) — Fast Whisper transcription combined with wav2vec2 phoneme-level alignment for tight word timestamps.
- [Montreal Forced Aligner (MFA)](https://montreal-forced-aligner.readthedocs.io/) — Kaldi-based acoustic forced aligner supporting dozens of pronunciation dictionaries.
- [MotionLyric AI Auto-Sync](https://motionlyric.com/ai-lyric-video-maker) — Hosted Demucs + dual-pass forced alignment (vocal stem vs. full mix) that flags uncertain lines for quick manual review.

---

## Audio, LRC, BPM & Key Utilities

- [MotionLyric BPM Finder](https://motionlyric.com/bpm-finder) — Free browser-local tempo detector with audible beat clicks and tap-tempo fallback (no audio upload).
- [MotionLyric Key Finder](https://motionlyric.com/key-finder) — Free browser-local musical key, relative key, and Camelot wheel detector (no audio upload).
- [LRCLIB](https://lrclib.net/) — Open, crowdsourced database of synced `.lrc` lyrics with a free public API.
- [FFmpeg](https://ffmpeg.org/) — Swiss-army CLI for remuxing audio/video, converting WAV to MP3, and burning ASS/SRT subtitles.

---

## Guides & Reference Specs

- [LRC File Format Specification (Wikipedia)](https://en.wikipedia.org/wiki/LRC_(file_format)) — Standard `[mm:ss.xx]` line timestamps and `<mm:ss.xx>` enhanced word-level LRC syntax.
- [WebCodecs API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/WebCodecs_API) — The browser hardware video/audio encoding API that enables client-side 1080p MP4 rendering without uploading masters.
- [Best Lyric Video Makers (2026 Comparison)](https://motionlyric.com/best-lyric-video-makers) — Transparent breakdown of local vs. cloud rendering, watermarks, and annual cost scenarios.
- [How to Make a Lyric Video Free Online](https://motionlyric.com/how-to-make-a-lyric-video) — Practical step-by-step guide covering audio prep, tap/LRC/auto-sync, and 16:9 vs. 9:16 export specs.
- [Lyric Video Workflow for Independent Musicians](https://motionlyric.com/lyric-video-maker-for-musicians) — Protecting unreleased masters and delivering both YouTube 16:9 and Reels 9:16 assets from one sync pass.

---

## Contributing

Pull requests are welcome! To keep this list genuinely useful:

1. Include real pricing models and free-tier limitations (watermarks, resolution caps, or login requirements).
2. State whether rendering runs locally or in the cloud, and whether timing is manual, speech-to-text, or forced alignment.
3. Keep descriptions factual and concise — no marketing superlatives.
4. Keep entries in logical or alphabetical order within each section.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc0.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, contributors have waived all copyright and related or neighboring rights to this list.
