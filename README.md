# declaude

A skill for Claude Code and OpenCode that strips the structural and rhetorical patterns
marking a document as AI-generated — the tells that survive a normal grammar pass.
Targets technical and academic prose (papers, specs, RFCs, theses, reports, design docs,
READMEs): identical openers across related-work and limitations entries, default
tricolons, "X is not Y; it is Z" reframes, a thesis restated three times, abstracts that
mirror the body, bolded section-pointer outlines, compulsive caveating, fake-provisional
framing, decorative formalism over thin content, and answer-shaping like "one miss, two
partials."

## Installation

### Claude Code

Copy the skill into Claude Code's skills directory:

```bash
mkdir -p ~/.claude/skills/declaude
cp SKILL.md ~/.claude/skills/declaude/
```

Or clone the repo directly into place:

```bash
git clone https://github.com/AbhinavMir/declaude.git ~/.claude/skills/declaude
```

### OpenCode

```bash
mkdir -p ~/.config/opencode/skills/declaude
cp SKILL.md ~/.config/opencode/skills/declaude/
```

### Verify

Start a new session and check the skill is discoverable:

```
/declaude
```

If it lists, the skill is installed. No restart of an existing session picks up a new
skill — open a fresh one.

## Usage

Invoke it explicitly with `/declaude`, or just ask in plain language — the skill triggers
on phrases like "remove AI tells", "de-slop this", "declaude this", "this reads like AI
wrote it", or "make this draft read like a human wrote it."

```
/declaude
Then paste or point at the document to clean up.
```

It reads the whole document (these tells are visible only at document scale), walks its
catalog finding every instance rather than the first, and rewrites in place — preserving
the argument, the evidence, and the coverage. It breaks patterns; it does not cut
substance.

## What's in the box

- `SKILL.md` — the skill: an 8-category catalog of tells, each paired with how to vary or
  cut instead of blank-delete, plus a quick-scan grep/eyeball table and a common-mistakes
  section.
- `README.md` — this file.

## Credits

The overused-word list in `SKILL.md` is seeded from
[nanxstats/llm-cliches](https://github.com/nanxstats/llm-cliches) (MIT licensed) — its
adjectives, nouns, and verbs catalogs of words that cluster in LLM-generated prose. Thanks
to [@nanxstats](https://github.com/nanxstats) for compiling them.
