# SoundStream42 Instrument Studio

**Version 0.9.0 Beta · ThoughtStream42**

A browser-based collection of seven playable virtual instruments with synthesized audio, interactive controls and a unified metallic interface.

[Open Instrument Studio](https://thoughtstream42.github.io/SoundStream/InstrumentStudio/) (once deployed).

## Instruments

| Instrument | Features |
| --- | --- |
| [Mini Keys](mini-keys.html) | Playable keyboard, sound controls and click-and-drag playing. |
| [Electronic Singing Bowl](singing-bowl.html) | Bowl modes, chakra settings, automatic strikes and interactive rim rubbing. |
| [Handpan](handpan.html) | Playable handpan with selectable sound profiles. |
| [Kalimba](kalimba.html) | Playable tines, strumming and automatic melodies. |
| [Irish Harp](irish-harp.html) | Realistic harp artwork, interactive strings, keyboard and automatic music. |
| [Tibetan Gong](tibetan-gong.html) | Manual and automatic gong strikes with resonance controls. |
| [Guitar Synth](guitar.html) | Guitar models, strumming, effects and overlapping sustained notes. |

## Getting started

1. Extract the ZIP archive.
2. Open `InstrumentStudio/index.html` in a modern browser.
3. Select an instrument from the menu.
4. Click or tap an instrument or its playback control to enable browser audio. Adjust volume before playing.

No build step or server-side application is required. A modern browser with Web Audio support is recommended. Browser audio policies may require a user gesture before playback.

## Deploy with GitHub Pages

For the existing `ThoughtStream42/SoundStream` repository:

1. Upload the entire `InstrumentStudio` folder to the root of the repository (or the configured Pages publishing directory).
2. Commit the files to the publishing branch.
3. In repository **Settings → Pages**, confirm the publishing source. For branch-based publishing from the root, choose **Deploy from a branch**, select your publishing branch and `/ (root)`.
4. After deployment, visit `https://thoughtstream42.github.io/SoundStream/InstrumentStudio/`.

The folder's `index.html` is its default entry point. Keep filenames and capitalization unchanged. This installation does not replace the parent SoundStream homepage. For a standalone repository, place the contents of `InstrumentStudio` at its publishing root instead.

## File structure

```text
InstrumentStudio/
├── index.html
├── mini-keys.html
├── singing-bowl.html
├── handpan.html
├── kalimba.html
├── irish-harp.html
├── tibetan-gong.html
├── guitar.html
└── README.md
```

## Beta status

This is a beta release. Live audio, pointer interactions, touchscreen behavior and browser compatibility should be tested before a stable release. The instruments synthesize sounds; they are not exact acoustic reproductions.

## Copyright

© 2026 ThoughtStream42. All rights reserved.

SoundStream42 v0.9.0 Beta

Designed and developed by ThoughtStream42 with AI assistance.

No open-source license is granted by this README. Rights in third-party or supplied artwork remain subject to their respective ownership and permissions.
