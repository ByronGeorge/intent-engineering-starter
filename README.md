# Intent Engineering Starter

A worked, copyable example of the **layered identity stack** for AI agents: a small set of
documents that give an agent not just instructions, but *judgment*: who it is, how it thinks,
and what call it should make when the instructions run out.

This is the practical companion to the **Intent Engineering** blog series by Byron Dupuis-George
([byrondgdev.com](https://byrondgdev.com)). The posts make the argument; this repo gives you the
files to start from.

> **What this is not.** Not a framework, not a library, not a runtime. There is nothing to
> install. These are plain Markdown documents and the conventions for arranging them. You copy
> them, rewrite them for your own agent, and point whatever runtime you use (Claude Code, an
> agent SDK, Cursor, your own loop) at them.

---

## The idea in one paragraph

Most agent configuration is a single system prompt that mixes four very different kinds of
information: who the agent is, how your team works, how it should make judgment calls, and what
to do operationally this week. Those change at wildly different rates. Collapse them into one
file and you can't evolve one without destabilizing the others. The fix is to **separate them by
how fast they change** and let each layer move at its own speed.

| Layer | Answers | Changes | Think of it as |
|-------|---------|---------|----------------|
| **SOUL** | *Who is this agent?* Personality, voice, cognitive patterns, values. | Once or twice a year | Identity |
| **GRAVITY** | *Whose world does it operate in?* The principal's priorities, tempo, and influence. | Quarterly | Culture |
| **INTENT** | *How should it decide when instructions run out?* Decision heuristics. | Every few months | Judgment |
| **CLAUDE** | *What does it do operationally?* Startup steps, tools, output format. | Weekly | Operations |

The stability spectrum is the whole point: **SOUL > GRAVITY > INTENT > CLAUDE**, most stable to
least. (The operational file is named `CLAUDE.md` here to match Claude Code's convention; rename
it `AGENTS.md`, `.cursorrules`, or whatever your runtime reads. The layering is the idea, not the
filename.)

## Advisory, deterministic, structural

Not all intent should be encoded the same way. The series draws three categories, and the third
one is the lesson that surprised me most:

- **Advisory:** guidance the model interprets (tone, priorities, cultural norms). Written in
  prose, trusted to the model. Flexes with context. *Can* be overridden by stronger signals.
- **Deterministic:** enforcement the system guarantees (permission gates, hooks that fire before
  a tool runs, which tools the agent can even see). The model can't override a wall.
- **Structural:** advisory *in spirit*, but only survives if you give it a fixed shape in the
  output. Telling an agent to "challenge your own conclusion" often does nothing, because there's
  no slot in its answer where that behavior would show up. Make it a **required, labeled section**
  the output must contain, and it appears reliably. Encode the intent as structure, not as a
  suggestion, or it can silently no-op.

Match the encoding to the stakes: cultural norms stay advisory, security boundaries go
deterministic, and the disciplines you actually want to *see in every answer* get encoded
structurally.

## What's in here

```
SOUL.md       A complete worked example: a fictional research + engineering
GRAVITY.md    assistant named "Sage." Read these four files top to bottom to
INTENT.md     see what a filled-in stack looks like, then copy them and
CLAUDE.md     rewrite the content for your own agent.
```

Nothing to install, and no separate blank templates. The worked example *is* the template:
copy the four files, keep the headings, replace Sage's content with your own. Sage is invented;
the structure is real. This is a v1 of the idea, meant to be forked and evolved, not a framework.

## How to use it

1. Read the four files top to bottom once, in stability order (SOUL, then GRAVITY, then INTENT,
   then CLAUDE). It takes ten minutes and shows you the shape.
2. Copy the four files into your agent's config directory.
3. Replace Sage's content with your own, for *your* agent and *your* principal. Start with SOUL
   (it grounds everything), then INTENT (your real decision heuristics, the ones you'd tell a
   trusted new hire).
4. Point your runtime at them. For Claude Code, `CLAUDE.md` is read automatically; the others get
   referenced from it. For other runtimes, concatenate or load them however that runtime expects.
5. Then go check whether it stuck. The series' Parts 2 and 3 are about *measuring* whether an
   agent actually uses its identity, and how to encode intent so it survives contact with the
   model. That measurement harness is a separate project; this repo is the identity layer it runs.

## The series

- **Giving AI Agents Identity** (Part 1): the layered stack and why judgment is the real frontier.
  [Read it](https://byrondgdev.com/posts/intent-engineering-giving-agents-identity/)
- **Making It Stick** (Part 2): how to encode intent so the agent actually uses it (structure
  beats disposition).
- **Grade the Grader** (Part 3): measuring whether intent transferred, and trusting the
  measurement.

## License and credit

Licensed under the **[MIT License](LICENSE)**: use it, copy it, adapt it, including in commercial
or closed projects. The only condition is that the copyright notice travels with substantial
copies. MIT keeps things simple and covers code too, in case this repo grows beyond Markdown.

If this repo helped and you want to cite it, there's a `CITATION.cff` and GitHub will show a
"Cite this repository" button. Author: **Byron Dupuis-George**.
