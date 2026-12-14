![teach-me-this-issue: see the bug run, propose a fix, break it, test it, open the PR](banner.svg)

# teach-me-this-issue

A [Claude Code](https://claude.com/claude-code) skill for learning to fix real open source issues. You give it an issue; Claude acts as a teacher instead of writing the fix. It walks you through understanding the issue, planning and implementing the fix, and verifying it, and it keeps track of what you have learned across sessions.

## How it works

Each session follows Pólya's four steps from *How to Solve It*: understand, plan, carry out, look back. It works on one issue at a time, and the skill enforces a few rules:

- **Concrete first.** The bug is shown as observable behavior (input, command or call, output) before any code or line number.
- **You propose first.** Claude asks for your approach before showing a solution. When you are stuck, it asks a narrower question instead of answering.
- **Retrieval.** After each concept, there is one short question to answer from memory.
- **Verify by running.** Claims are checked by running them: break the code, watch the test fail, restore, confirm `git status` is clean. Documentation claims are tested too.
- **Evidence-based progress.** A learning record is written only when you answer correctly or produce a working change. Having covered a topic is not enough.

Each session starts by reading your notes and learning records, and it picks the next step one level above the latest record.

## Install

```sh
git clone https://github.com/ruben-acevedo/teach-me-this-issue ~/.claude/skills/teach-me-this-issue
```

## Usage

Run it from the directory you want to use as the learning workspace:

```sh
mkdir ~/learning && cd ~/learning
claude
```

```
/teach-me-this-issue https://github.com/owner/repo/issues/123   # start this issue
/teach-me-this-issue owner/repo#123                             # same, short form
/teach-me-this-issue                                            # continue the issue in progress, or scan for a new one
```

Without an argument and with no issue in progress, Claude asks whether you want it to scan for issues. If you do, it shows 3–5 that fit your interests and level: open, unassigned, with no open PR and nobody claiming them in the comments, preferring `good first issue` or `help wanted` labels and projects that still merge outside PRs. If an issue needs something you haven't learned yet, it teaches that first as a smaller problem, then returns to the issue. It works on one issue at a time: starting a new one asks whether to pause the current one.

The skill only runs when invoked; Claude does not trigger it on its own. On the first run in a new directory, it asks which language you want to be taught in and which language you want the videos in (`NOTES.md`). The issue is the goal, so there is no separate mission to set. Once the issue is chosen, it asks only what you know of the programming language and tools that issue uses. If you ask it to propose an issue, it first asks your interests and general level (terminal, git, languages) so it can pick one that fits. The workspace then grows as follows:

```
NOTES.md            preferences, prior knowledge, interests, issue in progress
projects/<repo>/    your fork of the issue's project
RESOURCES.md        verified sources
learning-records/   NNNN-slug.md, one per demonstrated skill
lessons/            NNNN-slug.html, ~10 min each, with a quiz and a task
reference/          printable cheat sheets
assets/             shared CSS and quiz components
video/              Manim sources for narrated videos
```

Lessons are static HTML files that cite a source for each claim. Each one ends with a task you run yourself and report back in the chat.

An issue ends with your contribution: you open the PR from your fork and answer review. Claude reviews your drafts but never posts upstream for you.

## Narrated videos

On request, or when you struggle to picture the problem, a lesson can include a 2–3 minute animated video of the bug (and of the fix, once you have made it), narrated in Brazilian Portuguese, Spanish or English (set in `NOTES.md`). It needs:

- Python 3.12 with [uv](https://docs.astral.sh/uv/)
- [Manim](https://www.manim.community/) and [edge-tts](https://github.com/rany2/edge-tts)
- ffmpeg and the cairo/pango development libraries

edge-tts needs no account, but it sends the narration text to Microsoft's TTS service. See [VIDEO.md](VIDEO.md) for setup and the render process.

## Files

- `SKILL.md`: the skill.
- `VIDEO.md`: instructions for the narrated videos.

## Credits

Based on Matt Pocock's [`/teach`](https://github.com/mattpocock/skills) skill (MIT). The workspace layout, the use of the zone of proximal development and the quiz rules come from it. This version adds the focus on real issues with Pólya's method, the concrete-first and propose-first rules, verification by running code, evidence-only learning records, an explicit end-of-session criterion, and the narrated videos.
