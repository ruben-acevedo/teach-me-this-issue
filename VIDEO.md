# Narrated lesson video

A 2–3 minute video in pt-BR that shows the problem and the fix animated, made only with free tools: **Manim** (animation as Python code), **edge-tts** (voice; free, no account, but the narration text goes to Microsoft's service) and **ffmpeg**. The working example is `/home/ruben/dev/aprendizado-open-source/video/aula01.py`: copy it as the starting point.

## Setup (once)

Already installed: ffmpeg, the cairo/pango libraries, and the env `video/.venv` (Python 3.12, created with `uv` because Manim may not support the system Python). If it is missing:

```
sudo apt install -y ffmpeg libcairo2-dev libpango1.0-dev pkg-config
cd /home/ruben/dev/aprendizado-open-source/video && uv venv --python 3.12 .venv && uv pip install --python .venv/bin/python manim edge-tts
```

## Steps

1. **Script.** One scene per Pólya step, in the order: what the tool does (concrete) → the bug happening keystroke by keystroke → why (the code line, highlighted) → a related problem already solved → the fix (before/after) → the test red then green → the step-4 challenge as a question. The video stops at the challenge and never gives its answer: he still has to run the experiment.
2. **Narration.** One `NARRATION` entry per scene. Spell code the way it should be read aloud (`myfd` → "mai éfe dê", `/dev/null` → "barra dev barra nul"; say "token desconhecido", Portuguese for "unknown token", not `unknown-token`). Voice: `pt-BR-FranciscaNeural` (other options: `pt-BR-AntonioNeural`, `pt-BR-ThalitaMultilingualNeural`).
3. **Sync.** Each scene calls `self.narrate(key)` (it plays the cached mp3) and ends with `self.finish()` (it waits until the audio ends). Keep each scene's animations shorter than its audio.
4. **Preview** at low quality: `.venv/bin/manim -ql --disable_caching aulaNN.py AulaNN`. Then pull frames and look at them before the final render: `ffmpeg -i <mp4> -vf "fps=1/6,scale=640:-1,tile=4x4" -frames:v 3 sheet%d.png` into the scratchpad. Check for overlapping text, text running outside its boxes, and lost indentation.
5. **Final render:** `.venv/bin/manim -r 1920,1080 --fps 30 --disable_caching aulaNN.py AulaNN`. Copy the result to `lessons/NNNN-video.mp4` and embed it at the top of the lesson with `<video controls preload="metadata" src="NNNN-video.mp4">`.
6. **Hand-off.** You can see the frames but you cannot hear the audio: tell him so, and ask him which part sounds wrong so you can rewrite it.

## Gotchas

- `Text()` drops leading spaces, and non-breaking spaces do not help. Indent code lines by hand with a shift of `char width × number of leading spaces` (see `code_block` in `aula01.py`).
- Glyph indices in `Text` skip spaces: count `$ exec {myfd}` as `$`=0, `exec`=1–4, `{myfd}`=5–10.
- Fonts that are installed: `Ubuntu Mono` for code, `Ubuntu Sans` for text.
