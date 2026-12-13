# Gita narration

Recorded narration for the Gita app: every shloka of the Bhagavad Gita in Sanskrit, Hindi and English, each in a
female and a male voice. The app downloads a clip the first time its shloka is played.

- `v8/manifest.json` lists the clips that exist. The set is still being made, so the list grows.
- `v8/<chapter>/<chapter>_<verse>-<sa|hi|en>-<f|m>.mp3`: one clip. Mono, 24 kHz, about 30 kbit/s.

## Voices

Every clip is a computer-made (AI) voice. None is a recording or a copy of a real person's voice.

| Language | Voice | Licence of the voice model |
| --- | --- | --- |
| Sanskrit, Hindi | svara-TTS v1 (`kenpath/svara-tts-v1`) | Apache-2.0 |
| English | Orpheus TTS (`canopylabs/orpheus-3b-0.1-ft`), voices `tara` and `zac` | Apache-2.0 |

The sound is decoded with SNAC (`hubertsiuzdak/snac_24khz`, MIT).

## Text

- Sanskrit: the Bhagavad Gita (public domain).
- English: Annie Besant's translation, fourth edition, 1922 (public domain).
- Hindi: *Anasaktiyoga*, the Hindi edition of M. K. Gandhi's Gita rendering (Sasta Sahitya Mandal, 1930s; public
  domain in India).
