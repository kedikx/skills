# interview-me

Works through open questions with you one at a time, showing what each option leads to. You make
every decision.

## Principles

- **Your attention is the scarce resource.** Only what the decision at hand needs reaches you: no
  account of the work, nothing said twice.
- **Dependencies set the order.** The questions the others rest on come first, so each answer is
  given once and nothing is asked again.
- **The decisions are yours.** It proposes and recommends, drawing on the consequences of each
  option; it decides nothing itself.
- **Facts come from the project.** What can be looked up is not asked, and what the project doesn't
  show is said to be unknown.

## How it goes

- **The big picture first.** It starts with a short proposed answer and the list of questions
  behind it, without details, in the order it will take them: the questions the others depend on
  come first.
- **One question at a time.** For each option you see what it gives, what it costs, what it rules
  out and what could go wrong, including someone using it against you. One option is recommended,
  and you see why. What it can find in the project, it looks up instead of asking you.
- **It waits for your answer.** It repeats your answer in a line, says what it changes elsewhere,
  and goes on to the next question in the same message; you can turn to another one instead. It
  never asks again what you have already answered. If you answer with an option of your own, you
  see its consequences too.
- **Nothing is written until you say so.** At the end it sums up what you decided and what stays
  open, and tells you where it will save it. It saves only when you say so, and it changes nothing
  in the project during the interview. The file lists each decision with your reason and the
  consequences you weighed - nothing added - the options you turned down, and the file where it is
  to be applied.

The instructions the agent follows: [skills/interview-me/SKILL.md](skills/interview-me/SKILL.md).

## In the chat

```text
> /interview-me README of this repository

Proposed: one README at the root, all about interview-me - how an interview goes, how to install
it, where the records go.
Taken as settled: the subtitle, installation by copying the folder, English.

The form:
- One README, or another in the skill's folder
- The title
What it says:
- How an interview goes
- Starting it
- Settings

What the page says depends on which pages there are, so the form goes first.
Are these the points, in this order?

> yes

How many READMEs - the root one is a single line, "# skills" (README.md); whatever is in
skills/interview-me/ is copied to the user with the skill (installation, settled).

a) one, at the root - one page to keep, nothing extra copied; reworked with a second skill.
b) a catalog at the root, the page in the skill's folder - ready for more skills; a one-line
   catalog, and a README copied into the user's skills folder.
c) the page in the skill's folder only - an almost empty repository page.

Recommended: a) - one skill now, and nothing extra lands in the user's folder.

[ a) one, at the root ]  [ b) catalog + page ]  [ c) skill's folder only ]

> the simple one - one skill now, rework it when there are more

Taken: one README at the root, reworked when a second skill comes.
- The title follows from it: the page is about the skill.

The title - GitHub already shows the repository's name above the README.

a) # interview-me - the skill's name, its subtitle under it.
b) # skills - repeats the name above; the subtitle reads as a collection's.

Recommended: a) - the page is about the skill.

[ a) # interview-me ]  [ b) # skills ]

> a)

Taken: "# interview-me". The form is settled; what the page says comes next.

...

All settled: one README, "# interview-me", the steps retold with a link to SKILL.md, starting
in Claude Code with a line for other agents, one line of settings.
The record goes to interviews/2026-11-27-readme.md. Write?

> yes

Written: interviews/2026-11-27-readme.md
```

## Install

Copy the folder `skills/interview-me/` into `.claude/skills/` of a project, or into
`~/.claude/skills/` to have it in every project.

## Start

In Claude Code:

```
/interview-me <subject>
```

Without a subject, it takes the questions still open in your conversation. You can also just ask for
an interview in your own words.

Tested with Claude Sonnet and Opus; with Haiku it follows the rules less closely.

Other agents that support Agent Skills: put the folder where they look for skills, then ask for an
interview. Not tested.

## Settings

To choose where the decisions are saved, add a line like this to your project's `CLAUDE.md` or
`AGENTS.md`:

```markdown
- **Interview records:** `interviews/`, one per interview, named `<YYYY-MM-DD>-<subject>.md`.
```

Without it, the skill proposes a place, with its reason; you can name another. Each file follows
[template.md](skills/interview-me/template.md); your project's instructions can name another.

## Example

[An interview about this README](interviews/2026-11-27-readme.md).

## License

[MIT](LICENSE)
