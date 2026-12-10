# teach-me

**Stop watching AI solve problems for you. Learn to solve them yourself.**

`teach-me` is a [Claude Code](https://claude.com/claude-code) skill that turns Claude into a patient programming teacher. You bring a real issue from an open source project. Claude doesn't fix it for you: it helps you understand it, plan the fix, carry it out and check it, until you could do the next one on your own.

## Why

Coding agents are great at writing code, and that's the problem when you want to learn. You read the fix, nod along, and a week later you couldn't write it yourself. Following someone else's solution feels like understanding. Being able to produce it is something else.

`teach-me` uses what learning research says actually works: you try before you're shown, you answer from memory, and you check every claim by running the code. All of it happens on real code, in real projects, on the kind of issue you'd find in any repo's tracker.

## What a session looks like

1. **You see the problem.** Before any code, Claude shows you the bug as a user would see it, keystroke by keystroke.
2. **You propose the plan.** Claude asks how you would approach it. If you're stuck, it asks you a smaller question, not the answer.
3. **You prove it.** You break the code on purpose, watch the test fail, fix it, and watch it pass. The docs get checked too, because docs can be wrong.
4. **You look back.** You get one rule of thumb you can use again, and one question you answer from memory to lock it in.

When you get something right, it goes into a learning record, with evidence. Next session, Claude picks up exactly one step above where you are.

## What you get

- **A method, not a chatbot.** [Pólya's four steps](https://en.wikipedia.org/wiki/How_to_Solve_It) (understand, plan, carry out, look back), applied to real issues, one at a time.
- **Short lessons.** About 10 minutes each, in clean HTML that prints well, with sources for every claim and one primary source to read next.
- **Quizzes that don't give it away.** Every answer is the same length, the right one moves around, and each answer tells you why right away.
- **Reference sheets.** Printable cheat sheets distilled from your lessons, built up as you go.
- **Narrated videos** (optional). Short animated explainers of the bug and the fix, narrated in Brazilian Portuguese or Spanish, your choice. They're built only with free tools: [Manim](https://www.manim.community/), [edge-tts](https://github.com/rany2/edge-tts) and ffmpeg.
- **Memory of your progress.** Your mission, notes, resources and learning records live in plain files in your own folder. You own them, you can read them, and every session builds on them.

## Install

```sh
git clone https://github.com/ruben-acevedo/teach-me ~/.claude/skills/teach-me
```

## Use

Create a folder for your learning, open Claude Code in it, and run:

```
/teach-me
```

On the first run, Claude asks why you want to learn. That answer becomes your `MISSION.md`, and every lesson ties back to it. From then on the folder fills up as you learn:

```
MISSION.md          why you're learning
NOTES.md            your preferences and the issue in progress
RESOURCES.md        trusted sources and communities
learning-records/   what you've shown you understand
lessons/            short HTML lessons
reference/          printable cheat sheets
assets/             shared styles and quiz components
video/              source for the narrated videos
```

Come back to the same folder each time and run `/teach-me` to pick up where you left off.

### Videos

The videos need Python 3.12, [uv](https://docs.astral.sh/uv/), ffmpeg and the cairo/pango libraries. [VIDEO.md](VIDEO.md) has the one-time setup and the full process. The narration text is sent to Microsoft's free text-to-speech service.

## Credits

Built on Matt Pocock's [`/teach`](https://github.com/mattpocock/skills) skill (MIT license). It provided the workspace structure, the zone of proximal development and the quiz rules.

`teach-me` extends it with what worked in practice:

- a focus on real open source issues, guided by Pólya's four steps;
- "concrete first" and "you propose first" as explicit rules;
- every claim checked by running the code, including the docs' claims;
- learning records only on evidence, and a clear point at which a session is done;
- lessons that end with a real task, and narrated videos made with free tools.
