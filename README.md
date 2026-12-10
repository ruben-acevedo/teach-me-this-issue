# teach-me

A [Claude Code](https://claude.com/claude-code) skill that teaches me to understand problems and work out solutions on my own, using real issues from open source projects.

It does not solve the issue for me. It shows me the problem, asks me to propose the approach, confirms everything by running the code, and records what I have actually learned.

## How it works

- **Pólya's method** applied to a real issue: understand → plan → carry out → look back. One issue at a time.
- **Concrete first.** The visible behavior (keystroke by keystroke) comes before any code or line number.
- **I propose first.** The solution appears only after I have tried.
- **Retrieval practice.** One short question, answered from memory, after each concept.
- **Prove by running.** Break the code on purpose, run the tests, restore. Even what the documentation says gets tested.
- **Rules of thumb.** Every hard point ends with a reusable rule.
- **Short lessons** (~10 min) in HTML, with cited sources, a quiz with immediate feedback, and a real task at the end.
- **Optional narrated video**, made only with free tools (Manim + edge-tts + ffmpeg). See [VIDEO.md](VIDEO.md).
- **Learning records** written only on evidence (a correct answer, a working change), never just because a topic was covered.

## Files

- [`SKILL.md`](SKILL.md): the skill.
- [`VIDEO.md`](VIDEO.md): how to make a lesson's narrated video.

## Installation

```sh
git clone https://github.com/ruben-acevedo/teach-me ~/.claude/skills/teach-me
```

Then, in Claude Code: `/teach-me`.

The skill is made for me: it expects the workspace at `~/dev/aprendizado-open-source` (with `MISSION.md`, `NOTES.md`, `RESOURCES.md`, `learning-records/`, `lessons/`, `reference/` and `video/`), and it teaches in Brazilian Portuguese. To use it yourself, change the path, the name, and the language in `SKILL.md`.

## Credits

Based on Matt Pocock's [`/teach`](https://github.com/mattpocock/skills) skill (MIT license), which provided the workspace structure (mission, resources, learning records, lessons and references), the zone of proximal development, and the quiz rules.

Improved in a few ways, based on what worked in practice:

- a focus on real open source issues, guided by Pólya's four steps;
- "concrete first" and "I propose first" as explicit rules;
- every claim is confirmed by running the code, including claims from the documentation;
- learning records only on evidence, and a clear criterion for when a session is done;
- lessons that end with a real task, and narrated videos made with free tools.
