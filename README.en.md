<p align="center">
  <img src="assets/banner.svg" alt="ARK, Agent Rules Kit" width="100%">
</p>

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/idioma-português-60a5fa?style=flat-square" alt="Português"></a>
  <a href="README.en.md"><img src="https://img.shields.io/badge/language-english-1d4ed8?style=flat-square" alt="English"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/built_for-Claude_Code-0b1f3f?style=flat-square" alt="Built for Claude Code">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FPPrauchner%2FARK%2Fmain%2Fassets%2Fbadges.json&style=flat-square&query=%24.version&label=version&color=1d4ed8" alt="Current version">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FPPrauchner%2FARK%2Fmain%2Fassets%2Fbadges.json&style=flat-square&query=%24.commits&label=commits&color=2563eb" alt="Total commits">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FPPrauchner%2FARK%2Fmain%2Fassets%2Fbadges.json&style=flat-square&query=%24.adrs&label=ADRs&color=3b82f6" alt="ADRs">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FPPrauchner%2FARK%2Fmain%2Fassets%2Fbadges.json&style=flat-square&query=%24.languages&label=languages&color=60a5fa" alt="Languages with conventions">
</p>

<div align="justify">

ARK is the process kit I use to work with
[Claude Code](https://docs.anthropic.com/en/docs/claude-code). It makes the agent
follow the same path I'd expect from anyone on the team: start from an issue, write
the test first, commit in small pieces, open a PR, go through review and leave the
decisions on record. And it does that the same way across all my repositories.

</div>

> [!NOTE]
> ARK's source code is private. This page covers what it does and why it was
> designed this way.

<h2 align="center">Why it exists</h2>

<div align="justify">

An AI agent writes code fast, but on its own it doesn't take care of the rest. It
doesn't know why the issue was opened, says something works without running the
tests, lumps several changes into one commit and doesn't write down the decisions it
made. On a one-week project that goes unnoticed. On a semester-long team project it
turns into rework.

</div>

<div align="justify">

Instead of fixing that project by project, I gathered the rules into a single kit.
When I improve one of them, every repository picks up the new version, and each
project only keeps what is specific to it.

</div>

<h2 align="center">How the work moves</h2>

```mermaid
flowchart LR
    A([Ready issue]) --> B[Implementation<br/>with TDD]
    B --> C[Atomic<br/>commits]
    C --> D[Pull request]
    D --> E{Review}
    E -- changes --> B
    E -- approved --> F[Integration<br/>branch]
    F --> G((Merge to trunk<br/>by a person))

    classDef step fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#0b1f3f
    classDef gate fill:#1d4ed8,stroke:#0b1f3f,stroke-width:2px,color:#ffffff
    classDef human fill:#0b1f3f,stroke:#38bdf8,stroke-width:3px,color:#ffffff
    class A,B,C,D,F step
    class E gate
    class G human
```

<div align="justify">

Each step can be used on its own, with someone following along. `/exhaust` puts them
together: it takes the queue of ready issues, in priority order, and carries them one
at a time to the merge. It implements, opens the PR, reviews, fixes and merges with
no one watching. The one thing it doesn't do is merge into trunk. That call is still
a person's.

</div>

<div align="justify">

`/afk-queue` is the middle ground: it takes a batch of issues and implements them
all on a single branch, which becomes one PR for me to review. When the project knows
how to set up a fresh copy of the repository and run the tests in it, several issues
run at once, each in its own copy, and only the ones that finished cleanly make it
into the branch. Issues that depend on another one wait for the next round, with
that dependency already merged in.

</div>

<div align="justify">

When review asks for changes on a PR I'm following myself, `/fix-pr` fixes only
what it pointed out, on the PR's branch, and waits for my confirmation before
pushing.

</div>

<div align="justify">

When several PRs are waiting for review, `/review-pr` reviews them all in a single
call, with the reviewers working at the same time, and returns a summary with the
result for each one. If a PR's CI can't be read, it never comes out as approved.

</div>

<h2 align="center">Design decisions</h2>

<div align="justify">

When `/exhaust` works on its own, merges go to a separate integration branch that can
be thrown away as a whole. If a bug slips past review on the first issue, it doesn't
reach the main project before someone looks at it.

</div>

<div align="justify">

Review checks two different things: whether the PR does what the issue asks while
respecting what the project has already decided, and whether the code itself is
good. Each question has its own reviewer, and each reviewer's criteria are written
down in one place only. At one point the same rule lived copied in more than one command, and
the copies ended up drifting apart.

</div>

<div align="justify">

No unsupervised commit goes in with a failing test. And before implementing, the
agent reads the project's glossary and decision records (ADRs), which is where the
reason behind each choice lives.

</div>

<div align="justify">

None of ARK's text goes into the git history of the projects that use it. The
setup it creates in each repository stays on the local machine, so a public or
team repo doesn't carry the kit along in its history.

</div>

<div align="justify">

On a public repository anyone can comment on an issue, and an agent with terminal
access shouldn't take orders from a stranger. So the agent only reads comments from
people with write access to the repository; the rest are dropped before they reach
it. The exception is triage, which I do together with the agent: there it needs to
see the reply from whoever opened the issue, so it reads every comment, but the
outside ones arrive flagged and count as information, never as requests. The
reviewers don't even get a terminal: they receive the diff and the PR as files and
only read.

</div>

<h2 align="center">Where it's been used</h2>

<div align="justify">

An early version of ARK organized the work of the six-person team behind
[SAGA](https://github.com/PPrauchner/SAGA-Sistema-de-Acompanhamento-e-Gestao-Academica),
a management system for graduate programs. It has since reached version 15
and now runs across my repositories, from college assignments to a production
system for a nonprofit.

</div>

<h2 align="center">Credits</h2>

<div align="justify">

Some supporting skills, such as `tdd`, `grill-me` and `triage`, come from
[mattpocock/skills](https://github.com/mattpocock/skills), under the MIT license. The
agent's behavioral principles build on
[multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills).
The workflow, agents, rules and architecture decisions are my own.

</div>

<h2 align="center">Contact</h2>

<p align="center">ARK is still in development. I also help small teams set up this workflow in their own repositories. If it makes sense for yours, reach out on LinkedIn.</p>

<p align="center">
  <a href="mailto:pietro.mprauchner@gmail.com"><img src="https://img.shields.io/badge/e--mail-pietro.mprauchner%40gmail.com-1d4ed8?style=flat-square&logo=gmail&logoColor=white" alt="E-mail"></a>
  <a href="https://github.com/PPrauchner"><img src="https://img.shields.io/badge/github-PPrauchner-0b1f3f?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://www.linkedin.com/in/pietroprauchner/"><img src="https://img.shields.io/badge/linkedin-pietroprauchner-2563eb?style=flat-square" alt="LinkedIn"></a>
</p>
