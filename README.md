# teach-me

A [Claude Code](https://claude.com/claude-code) skill for learning to work on real open source issues. Claude acts as a teacher, not as the one who writes the fix: it walks you through understanding the issue, planning and implementing the fix, and verifying it, and it keeps track of what you have learned across sessions.

## How it works

Each session follows Pólya's four steps from *How to Solve It*: understand, plan, carry out, look back. It works on one issue at a time, and the skill enforces a few rules:

- **Concrete first.** The bug is shown as observable behavior (input, output, keystrokes) before any code or line number.
- **You propose first.** Claude asks for your approach before showing a solution. When you are stuck, it asks a narrower question instead of answering.
- **Retrieval.** After each concept, there is one short question to answer from memory.
- **Verify by running.** Claims are checked by running them: break the code, watch the test fail, restore, confirm `git status` is clean. Documentation claims are tested too.
- **Evidence-based progress.** A learning record is written only when you answer correctly or produce a working change. Having covered a topic is not enough.

Each session starts by reading your mission, notes and learning records, and it picks the next step one level above the latest record.

## Install

```sh
git clone https://github.com/ruben-acevedo/teach-me ~/.claude/skills/teach-me
```

## Usage

Run it from the directory you want to use as the learning workspace:

```sh
mkdir ~/learning && cd ~/learning
claude
> /teach-me
```

The skill only runs when invoked; Claude does not trigger it on its own. On the first run it asks what you are learning for and writes `MISSION.md`. The workspace then grows as follows:

```
MISSION.md          goal; every lesson is tied to it
NOTES.md            preferences, prior knowledge, issue in progress
RESOURCES.md        verified sources and communities
learning-records/   NNNN-slug.md, one per demonstrated skill
lessons/            NNNN-slug.html, ~10 min each, with a quiz and a task
reference/          printable cheat sheets
assets/             shared CSS and quiz components
video/              Manim sources for narrated videos
```

Lessons are static HTML files that cite a source for each claim. Each one ends with a task you run yourself and report back in the chat.

## Narrated videos

Optionally, a lesson can include a 2–3 minute animated video of the bug and the fix, narrated in Brazilian Portuguese or Spanish (set in `NOTES.md`). It needs:

- Python 3.12 with [uv](https://docs.astral.sh/uv/)
- [Manim](https://www.manim.community/) and [edge-tts](https://github.com/rany2/edge-tts)
- ffmpeg and the cairo/pango development libraries

edge-tts needs no account, but it sends the narration text to Microsoft's TTS service. See [VIDEO.md](VIDEO.md) for setup and the render process.

## Files

- `SKILL.md`: the skill.
- `VIDEO.md`: instructions for the narrated videos.

## Credits

Based on Matt Pocock's [`/teach`](https://github.com/mattpocock/skills) skill (MIT). The workspace layout, the use of the zone of proximal development and the quiz rules come from it. This version adds the focus on real issues with Pólya's method, the concrete-first and propose-first rules, verification by running code, evidence-only learning records, an explicit end-of-session criterion, and the narrated videos.
