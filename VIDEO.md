# Narrated lesson video

A 2–3 minute video that shows the problem and the fix animated, made only with free tools: **Manim** (animation as Python code), **edge-tts** (voice; free, no account, but the narration text goes to Microsoft's service) and **ffmpeg**. If `video/` already has a lesson script, copy the latest one as the starting point.

## Language

The narration is in Brazilian Portuguese or Spanish, and the learner chooses. Use the language recorded in `NOTES.md`; if there is none, ask which one and record the answer there. On-screen text follows the narration's language; code stays as it is.

| Language | Voices |
|----------|--------|
| Brazilian Portuguese | `pt-BR-FranciscaNeural`, `pt-BR-AntonioNeural`, `pt-BR-ThalitaMultilingualNeural` |
| Spanish (Spain) | `es-ES-ElviraNeural`, `es-ES-AlvaroNeural`, `es-ES-XimenaNeural` |
| Spanish (Mexico) | `es-MX-DaliaNeural`, `es-MX-JorgeNeural` |

## Setup (once)

You need ffmpeg, the cairo/pango libraries, and the env `video/.venv` (Python 3.12, created with `uv` because Manim may not support the system Python). If they are missing:

```
sudo apt install -y ffmpeg libcairo2-dev libpango1.0-dev pkg-config
cd video && uv venv --python 3.12 .venv && uv pip install --python .venv/bin/python manim edge-tts
```

## Steps

1. **Script.** One scene per Pólya step, in the order: what the tool does (concrete) → the bug happening keystroke by keystroke → why (the code line, highlighted) → a related problem already solved → the fix (before/after) → the test red then green → the step-4 challenge as a question. The video stops at the challenge and never gives its answer: the learner still has to run the experiment.
2. **Narration.** One `NARRATION` entry per scene, in the chosen language. Spell code the way it should be read aloud in that language, and translate identifiers that carry meaning:

   | Code | Portuguese | Spanish |
   |------|------------|---------|
   | `myfd` | "mai éfe dê" | "mai efe de" |
   | `/dev/null` | "barra dev barra nul" | "barra dev barra nul" |
   | `unknown-token` | "token desconhecido" | "token desconocido" |

3. **Sync.** Each scene calls `self.narrate(key)` (it plays the cached mp3) and ends with `self.finish()` (it waits until the audio ends). Keep each scene's animations shorter than its audio.
4. **Preview** at low quality: `.venv/bin/manim -ql --disable_caching lessonNN.py LessonNN`. Then pull frames and look at them before the final render: `ffmpeg -i <mp4> -vf "fps=1/6,scale=640:-1,tile=4x4" -frames:v 3 sheet%d.png` into a temporary folder. Check for overlapping text, text running outside its boxes, and lost indentation.
5. **Final render:** `.venv/bin/manim -r 1920,1080 --fps 30 --disable_caching lessonNN.py LessonNN`. Copy the result to `lessons/NNNN-video.mp4` and embed it at the top of the lesson with `<video controls preload="metadata" src="NNNN-video.mp4">`.
6. **Hand-off.** You can see the frames but you cannot hear the audio: tell the learner so, and ask which part sounds wrong so you can rewrite it.

## Gotchas

- `Text()` drops leading spaces, and non-breaking spaces do not help. Indent code lines by hand with a shift of `char width × number of leading spaces` (a small `code_block` helper in the script).
- Glyph indices in `Text` skip spaces: count `$ exec {myfd}` as `$`=0, `exec`=1–4, `{myfd}`=5–10.
- Use a monospace font for code (e.g. `Ubuntu Mono`) and a sans font for text (e.g. `Ubuntu Sans`); check they are installed with `fc-list | grep -i <font>`, or Manim falls back to another font.
