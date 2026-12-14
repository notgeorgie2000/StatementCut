# ✂️ StatementCut

**Turn a filmed statement into a captioned short video, in your browser.**
Vertical (9:16) for Reels, TikTok and Shorts, or widescreen (16:9) for YouTube and Facebook. Captions in Greek, English, Turkish, French or Russian, and **any language** via Happy Scribe or your own subtitles.

> Ελληνικά: Μετατρέψτε μια βιντεοσκοπημένη δήλωση σε σύντομο βίντεο με υπότιτλους, απευθείας στον browser σας.
> Türkçe: Kayıtlı bir açıklamayı tarayıcınızda altyazılı kısa bir videoya dönüştürün.
> Français : transformez une déclaration filmée en courte vidéo sous-titrée, dans votre navigateur.
> Русский: превратите записанное заявление в короткое видео с субтитрами прямо в браузере.

![The StatementCut editor](docs/editor.png)

**Try it:** https://notgeorgie2000.github.io/StatementCut/

---

## What it does

**Cut**
- Visual timeline with picture strip and sound waveform; drag to select and remove any part
- Automatic removal of long pauses and of silence or stray noises at the start and end
- Undo, restore any cut, frame-by-frame stepping, keyboard shortcuts

**Captions**
- Import subtitles from [Happy Scribe](https://www.happyscribe.com) (SRT/VTT, one or two files), transcribe on your own device with Whisper, use the OpenAI API with your own key, or paste the text
- Short captions (up to 4 words) with highlighted keywords, emoji pop-ups and several styles and fonts
- Capitals written correctly for each language (Greek without accents, Turkish dotted İ, French with accents)

**Make it watchable**
- **Hook:** open with the strongest moment, with a "Coming up…" label (in the video's language), black-and-white look, big quote, countdown ring, and transitions such as ⏪ Rewind, "X seconds earlier" clock, wipe, zoom-through or glitch
- **Zoom cuts** in or out, with optional whoosh, flash, punch or blur
- **B-roll** photos and clips (full screen or as a card), placed at exact times, with the option to hide captions while they show
- **Speaker names and titles just below the captions**: set up to three speakers (e.g. presenter, MP, mayor) and mark each change of speaker at the playhead, or give Speakers 2 and 3 an "Appears at" time and duration; ideal for interviews and panels
- Title, source line, fact cards, name tag, call to action and logo
- Background music that dips under speech

**Export**
- Standard **MP4** (H.264 + AAC) at 1080p or 720p, vertical or widescreen
- Built frame by frame, so it keeps working if you switch to another tab
- `.srt` subtitle file and project files you can save and reopen

![Output examples: an English hook, a French "3 seconds earlier" transition, Greek captions](docs/vertical-frames.png)

## Languages

Choose the **Video language** in tab 1 or 2:

| Language | Automatic transcription | Happy Scribe / your own subtitles |
|---|---|---|
| Ελληνικά (Greek), the default | ✅ on-device Whisper or OpenAI | ✅ |
| English | ✅ | ✅ |
| Türkçe (Turkish) | ✅ | ✅ |
| Français (French) | ✅ | ✅ |
| Русский (Russian) | ✅ | ✅ |
| **Any other language** | OpenAI (detects the language) | ✅ choose **Other** |

With **Happy Scribe**, any language it supports works: transcribe there, export SRT or VTT, and load the file. The language setting also controls how capitals are written, the default hook texts ("ΣΕ ΛΙΓΟ…", "COMING UP…", "BİRAZDAN…", "À SUIVRE…", "ДАЛЕЕ…") and the wording of the "X seconds earlier" transition. The tool's own menus are in English.

## How to use

1. Open the tool and add a video (vertical or widescreen).
2. **✂ Cut:** remove what you don't need.
3. **Captions:** pick the video language, load your Happy Scribe file (or pick another engine) and press *Generate captions*, or *✨ Auto-make* in tab 1 to do the cutting, captions, hook and zooms in one go.
4. Check the captions, adjust the style, hook, B-roll and music.
5. **Export** and upload the MP4.

## Privacy

Your video **never leaves your device**. Editing, captions and the MP4 export all happen in your browser.

| What | Where it goes |
|---|---|
| Your video and audio | Stays on your device |
| Happy Scribe subtitles | You export them from Happy Scribe and load the file; nothing is sent |
| On-device Whisper | The speech model is downloaded once (Hugging Face via jsDelivr); audio stays on your device |
| OpenAI transcription (optional) | Audio is sent to OpenAI using **your own** API key, which is stored only in your browser if you tick *Remember* |
| Fonts and code libraries | Loaded from Google Fonts and jsDelivr |

There is no account, no server and no tracking.

## Browser support

Works best in **Chrome or Edge** on desktop. Safari 17+ works. In browsers without the needed video encoder (some Firefox versions), export falls back to recording the preview in real time.

## Running it yourself

It's a single file with no build step. Download `index.html` and open it in Chrome, or serve the folder:

```bash
python3 -m http.server 8000
```

then open http://localhost:8000.

To host your own copy, fork this repository and enable **Settings → Pages → Deploy from branch → main / (root)**.

## Notes

- The code also contains optional AI-assisted features (caption review, hook and clip suggestions, results analysis). They only switch on when the tool runs as a Claude artifact and are hidden in this standalone version.
- Use music and footage you have the rights to.

## Credits

- [Mediabunny](https://github.com/Vanilagy/mediabunny) (MPL-2.0): MP4 encoding and decoding
- [Transformers.js](https://github.com/huggingface/transformers.js) (Apache-2.0) and OpenAI Whisper models: on-device transcription
- Fonts from [Google Fonts](https://fonts.google.com) (SIL Open Font License)

## License

[MIT](LICENSE)
