# teach-me

A [Claude Code](https://claude.com/claude-code) skill that teaches you to understand problems and work out solutions on your own, using real issues from open source projects.

It does not solve the issue for you. It shows you the problem, asks you to propose the approach, confirms everything by running the code, and records what you have actually learned.

## How it works

- **Pólya's method** applied to a real issue: understand → plan → carry out → look back. One issue at a time.
- **Concrete first.** The visible behavior (keystroke by keystroke) comes before any code or line number.
- **You propose first.** The solution appears only after you have tried.
- **Retrieval practice.** One short question, answered from memory, after each concept.
- **Prove by running.** Break the code on purpose, run the tests, restore. Even what the documentation says gets tested.
- **Rules of thumb.** Every hard point ends with a reusable rule.
- **Short lessons** (~10 min) in HTML, with cited sources, a quiz with immediate feedback, and a real task at the end.
- **Optional narrated video** in Brazilian Portuguese or Spanish, your choice, made only with free tools (Manim + edge-tts + ffmpeg). See [VIDEO.md](VIDEO.md).
- **Learning records** written only on evidence (a correct answer, a working change), never just because a topic was covered.

## Files

- [`SKILL.md`](SKILL.md): the skill.
- [`VIDEO.md`](VIDEO.md): how to make a lesson's narrated video.

## Installation

```sh
git clone https://github.com/ruben-acevedo/teach-me ~/.claude/skills/teach-me
```

Then create a folder for your learning, open Claude Code in it, and run `/teach-me`. That folder becomes the workspace: on the first run the teacher asks why you want to learn (`MISSION.md`), and from then on it keeps your notes, resources, learning records, lessons, reference sheets and video sources there.

## Credits

Based on Matt Pocock's [`/teach`](https://github.com/mattpocock/skills) skill (MIT license), which provided the workspace structure (mission, resources, learning records, lessons and references), the zone of proximal development, and the quiz rules.

Improved in a few ways, based on what worked in practice:

- a focus on real open source issues, guided by Pólya's four steps;
- "concrete first" and "you propose first" as explicit rules;
- every claim is confirmed by running the code, including claims from the documentation;
- learning records only on evidence, and a clear criterion for when a session is done;
- lessons that end with a real task, and narrated videos made with free tools.
