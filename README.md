# MP3-Mandarin-ABT-LXX-TC

Verse-by-verse Bible audio dataset in MP3 format with Mandarin narration for the **Accord Bible Translation of the Septuagint — Traditional Chinese (ABT-LXX-TC)**.

## Dataset Overview

- **Translation:** Accord Bible Translation of the Septuagint — Traditional Chinese (ABT-LXX-TC; based on Rahlfs 1935)
- **Language / Voice:** Mandarin Chinese (`zh-CN-XiaoxiaoNeural`)
- **Coverage:** 54 books, 1,136 chapters (28,861 verse MP3 files), including the deuterocanonical/apocryphal books of the LXX: Baruch, Bel and the Dragon, Susanna, 1 Esdras, Epistle of Jeremiah, Judith, 1–4 Maccabees, Sirach, Tobit, Wisdom of Solomon, Psalms of Solomon, and the Odes
- **Archives:** 55 `.zip` files (~1.34 GB total; each archive is under 99 MB to comply with GitHub file size limits, with longer books split by chapter range)
- **Format:** MP3 (native MP3 output streamed by `edge-tts`)

### Directory & File Structure

Extracting all `.zip` archives into a single directory produces one folder per chapter and one MP3 file per verse:

```text
<book>_<chapter>/ABT-LXX-TC_<book>_<chapter>_<verse>.mp3
```

For example, Genesis 1:1 is stored at:

```text
1_1/ABT-LXX-TC_1_1_1.mp3
```

Archive filenames use the LXX book numbers used by the source text, followed by the chapter range when a book is split, e.g. `19_Psalms_1-136.zip`, `87_Sirach.zip`.

## How It Was Generated

This audio dataset was synthetically generated using AI text-to-speech rather than human narration:

- **Script:** [`build_audio_mandarin_edge.py`](https://github.com/accordbible/data/blob/main/scripts/audio/build_audio_mandarin_edge.py)
- **Speech Model:** Microsoft Edge TTS (`edge-tts`), voice `zh-CN-XiaoxiaoNeural`
- **Encoding:** `edge-tts` streams MP3 audio directly; each verse is written as its own `.mp3` file
- **Source Text:** Plain verse text read from `ABT-LXX-TC.bible` (`VersesPlain` table), with markup tags stripped before synthesis

## License

<a href="https://github.com/accordbible/MP3-Mandarin-ABT-LXX-TC">MP3-Mandarin-ABT-LXX-TC</a> © 2026 by <a href="https://github.com/accordbible">AccordBible</a> is licensed under <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International</a><img src="https://mirrors.creativecommons.org/presskit/icons/cc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/by.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/nc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/sa.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;">
