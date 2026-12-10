# Narrated lesson video

A 2–3 minute animated video of the problem (and of the fix, once the learner has made it), made only with free tools: **Manim** (animation as Python code), **edge-tts** (voice; free, no account, but the narration text goes to Microsoft's service) and **ffmpeg**. If `video/` already has a lesson script, copy the latest one as the starting point.

## Language

The narration is in Brazilian Portuguese, Spanish or English: use the video language recorded in `NOTES.md`; if there is none, ask which one and record the answer there. On-screen text follows the narration's language; code stays as it is.

| Language | Voices |
|----------|--------|
| Brazilian Portuguese | `pt-BR-FranciscaNeural`, `pt-BR-AntonioNeural`, `pt-BR-ThalitaMultilingualNeural` |
| Spanish (Spain) | `es-ES-ElviraNeural`, `es-ES-AlvaroNeural`, `es-ES-XimenaNeural` |
| Spanish (Mexico) | `es-MX-DaliaNeural`, `es-MX-JorgeNeural` |
| English (US) | `en-US-AriaNeural`, `en-US-GuyNeural`, `en-US-JennyNeural` |
| English (UK) | `en-GB-SoniaNeural`, `en-GB-RyanNeural` |

## Setup (once)

You need ffmpeg, the cairo/pango libraries (Debian/Ubuntu: the `apt` line below; macOS: `brew install ffmpeg cairo pango pkg-config`), and the env `video/.venv` (Python 3.12, created with `uv` because Manim may not support the system Python). If they are missing:

```
sudo apt install -y ffmpeg libcairo2-dev libpango1.0-dev pkg-config
cd video && uv venv --python 3.12 .venv && uv pip install --python .venv/bin/python manim edge-tts
```

## Steps

1. **Script.** The video covers only what the learner has already worked out, plus the question for their current step. Order: what the project does (concrete) → the bug happening, input to output → why (the code line, highlighted) → a related problem already solved → the question for their current step. Add the fix (before/after) and the test going red then green only once they have made that fix themselves. The video ends on the question and never gives its answer.
2. **Narration.** One `NARRATION` entry per scene, in the chosen language. Spell code the way it should be read aloud in that language, and translate identifiers that carry meaning:

   | Code | Portuguese | Spanish | English |
   |------|------------|---------|---------|
   | `stderr` | "ésse tê dê érre" | "ese te de erre" | "standard error" |
   | `/dev/null` | "barra dev barra nul" | "barra dev barra nul" | "slash dev slash null" |
   | `unknown-token` | "token desconhecido" | "token desconocido" | "unknown token" |

3. **Sync.** Each scene calls `self.narrate(key)` (it plays the cached mp3) and ends with `self.finish()` (it waits until the audio ends). Keep each scene's animations shorter than its audio.
4. **Preview** at low quality: `.venv/bin/manim -ql --disable_caching lessonNN.py LessonNN`. Then pull frames and look at them before the final render: `ffmpeg -i <mp4> -vf "fps=1/6,scale=640:-1,tile=4x4" -frames:v 3 sheet%d.png` into a temporary folder. Check for overlapping text, text running outside its boxes, and lost indentation.
5. **Final render:** `.venv/bin/manim -r 1920,1080 --fps 30 --disable_caching lessonNN.py LessonNN`. Copy the result to `lessons/NNNN-video.mp4` and embed it at the top of the lesson with `<video controls preload="metadata" src="NNNN-video.mp4">`.
6. **Hand-off.** You can see the frames but you cannot hear the audio: tell the learner so, and ask which part sounds wrong so you can rewrite it.

## Gotchas

- `Text()` drops leading spaces, and non-breaking spaces do not help. Indent code lines by hand with a shift of `char width × number of leading spaces` (a small `code_block` helper in the script).
- Glyph indices in `Text` skip spaces: count `$ git status` as `$`=0, `git`=1–3, `status`=4–9.
- Use a monospace font for code (e.g. `Ubuntu Mono`) and a sans font for text (e.g. `Ubuntu Sans`); check they are installed with `fc-list | grep -i <font>`, or Manim falls back to another font.
