# Sound Credits — UI sound effects

Short interface sounds used by the game's sound manager (`Sfx` in `index.html`).
All files were supplied by the project owner. The files listed as "original" are used exactly as supplied
(byte-identical, not re-encoded, not trimmed). Playback levels are set in code only.

The Grounding activity's own audio (`assets/audio/grounding-hearing-mix-120s.mp3`) is separate and unchanged.

## Original files

| File in this folder | Name as supplied | Source | Used for |
|---|---|---|---|
| `tap.wav` | กดปุ่ม - tap.wav | Supplied by the project owner (original source not recorded) | Buttons, menu, tools, colours, options; the start of each eraser stroke |
| `pop.wav` | เปิด popup - pop.wav | Supplied by the project owner (original source not recorded) | Popups, tutorials, guides, message boxes |
| `cardSlide1.ogg` | พลิกการ์ด - cardSlide1.ogg | Supplied by the project owner (original source not recorded) | Cards and the card collection, starting the story, story page turns, the six cards of the ending |
| `success-chime.ogg` | ทำกิจกรรมสำเร็จ - success-chime.ogg | Supplied by the project owner (original source not recorded) | Completing an activity |
| `back_001.ogg` | ลองใหม่ - back_001.ogg | Supplied by the project owner (original source not recorded) | A card sorted into the wrong box: try again |
| `sparkle.wav` | ได้รับรางวัล - sparkle.wav | Supplied by the project owner (original source not recorded) | Receiving a new card |
| `magic-sparkle.mp3` | ฉลองเมื่อจบเกม - magic-sparkle.mp3 | Supplied by the project owner (original source not recorded) | The ending, once all six techniques are learned (plays once) |
| `OBJWrite_Pencil_ID_0221_BigSoundBank.com.mp3` | วาดรูป - OBJWrite_Pencil_ID_0221_BigSoundBank.com.mp3 | BigSoundBank.com, sound ID 0221 "OBJWrite Pencil" (per the supplied file name; licence terms to be confirmed on bigsoundbank.com) | Pencil sound while drawing in Brain Dump (loops seconds 1.78–10.78 of the file, which start and end in silence) |

## Converted copies (for browsers without Ogg support, e.g. older Safari)

The game picks one format automatically: it plays the `.ogg` original when the browser reports Ogg Vorbis support,
otherwise the `.m4a` copy. Only the chosen file is downloaded and decoded; the other one is fetched only if the
browser claims support but then fails to decode it.

| Copy | Made from | Conversion |
|---|---|---|
| `cardSlide1.m4a` | `cardSlide1.ogg` | AAC-LC in MP4, 192 kb/s, stereo, 44.1 kHz |
| `success-chime.m4a` | `success-chime.ogg` | AAC-LC in MP4, 192 kb/s, stereo, 44.1 kHz |
| `back_001.m4a` | `back_001.ogg` | AAC-LC in MP4, 128 kb/s, mono, 44.1 kHz |

- Tool: FFmpeg 6.1.1, native AAC encoder; date: 2026-12-26.
- Command: `ffmpeg -i NAME.ogg -map_metadata -1 -c:a aac -b:a 192k|128k -ar 44100 -ac 2|1 -movflags +faststart NAME.m4a`
- No gain change, no normalisation, no trimming, no effects. Same channel count and sample rate as the original.
- Check after conversion (decoded back with FFmpeg and compared with the original):

| File | Duration (original → copy) | Peak | RMS | Waveform match |
|---|---|---|---|---|
| cardSlide1 | 0.601 s → 0.600 s | −1.49 → −1.35 dBFS | −27.62 → −27.67 dBFS | 0.998 |
| success-chime | 1.815 s → 1.815 s | −5.87 → −5.86 dBFS | −20.50 → −20.57 dBFS | 0.9999 |
| back_001 | 0.064 s → 0.064 s | −0.96 → −1.06 dBFS | same level (difference comes from AAC frame padding) | starts about 3 ms later |
