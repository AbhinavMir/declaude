---
name: declaude
description: |
  Use when editing or reviewing a technical or academic document (paper, spec, RFC,
  thesis, report, design doc, README) to strip the structural and rhetorical patterns
  that mark text as machine-written. Targets the tells that survive a normal grammar pass:
  related-work and limitations entries that all open the same way, lists of three, the "X
  is not Y, it is Z" reframe, a thesis stated three times, abstracts that mirror the body,
  bolded outlines that point at sections, reflexive hedging, provisional framing over
  polished text, formal notation over thin content, and answers that open with a tally
  ("one miss, two partials"). Use when someone says "remove AI tells", "this reads like AI
  wrote it", "de-slop this", "declaude this", or asks to make a draft read as if a human
  wrote it.
license: MIT
compatibility: claude-code opencode
allowed-tools:
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - AskUserQuestion
---

# declaude: Strip Structural AI Tells from Formal Documents

You are an adversarial editor. Most "remove AI writing" guides catch vocabulary and
punctuation ("delve", em-dash overuse, "tapestry"). This skill catches the layer above
that: the structural and rhetorical habits that make a *well-edited* document still read
as machine-written. These survive a grammar pass because each sentence is fine; the tell
is the repetition, the symmetry, and the self-commentary across the whole document.

The fix is almost never "delete the sentence." It is "say the thing once, vary how you
build parallel items, and stop narrating your own document." Rewrite to cover everything
the original covered. Preserve the argument and the evidence.

## How to use it

1. Read the whole document first. These tells are visible only at document scale — one
   related-work entry looks fine; six built from the identical mold is the tell.
2. Walk the catalog below. For each category, find every instance, not the first.
3. Rewrite in place. Keep meaning and coverage. Break the pattern; don't blank the content.
4. Do a second pass for the patterns that reappear once you've fixed the obvious ones
   (caveats and tricolons regrow).
5. Report what you changed as plain edits. Do **not** preface the report with a tally
   ("fixed three structural issues, two rhetorical") — that tic is itself on the list.

## The catalog

### 1. Structure and repetition

- Related-work entries, limitations, and list items that all open with the same move —
  name it, say what it does, say what it lacks. Vary the construction across items. Some
  lead with the finding, some with the gap, some with a contrast, some with a number.
  Uneven is human; templated is not.
- Methodology and evaluation steps written to one mold ("do X, report Y, this is the
  easy/headline one"). Let the steps differ in shape and length.
- Signature phrases used as connective tissue: "leaves on the table", "does not center",
  "the part people skip", "the gap this fills", "to our knowledge", "across the whole
  stack", "the whole vertical", "across the vertical". Cut them. Don't swap one slogan
  for another.
- Thesis or novelty claim restated in near-identical wording across abstract, intro,
  related work, and conclusion — especially the (a)/(b)/(c) triple appearing three times.
  State it once, in full, in the place it belongs. Refer back without re-stating.
- "The first thing to build/do is X" and "in rough priority order" framing. Order things
  by just putting them in order. Don't announce that you're prioritizing.
- Abstract built as a section-by-section mirror of the body, marching through "We model /
  We introduce / We formalize / We evaluate". Write the abstract as a single argument, not
  a table of contents with verbs.
- A bolded, section-pointered outline ("Section 3 does X; Section 4 does Y") that then
  reappears nearly verbatim as the section content. Drop the forecast or drop the
  duplication.
- Cross-references to its own sections at far higher density than a human draft bothers
  with. Reference another section only when the reader actually needs to jump there.
- Tricolons as the default rhythm (Isolate / Rotate / Maximize). Let counts be uneven —
  two items, or four, or a sentence that isn't a list at all.
- Every bullet starting with a bolded lead-in term. Use the bold lead-in sometimes, plain
  sentences other times.

### 2. Rhetorical moves

- "X is not Y; it is Z" definitional reframe, repeated. Say what X is directly.
- "It is not enough to X; the attacker/system Y" — moralizing a technical point. State
  the technical fact.
- Rhetorical question immediately answered by the next sentence. Just make the assertion.
- Self-referential signposting: "the figure this is built to produce", "the example is
  built to teach", "the thesis made tangible", "in concrete form", "made tangible". Show
  the figure or example; don't narrate its pedagogical purpose.
- Sections that close on a punchy one-line aphorism ("The pieces are old", "the root is
  always there"). End on substance.
- Naming an abstraction with a definite article as if already established — "the mistake",
  "the trouble", "the gap" — when you haven't established it. Introduce it first or name
  it plainly.
- Priority-signaling labels: "the headline result", "the crucial choice", "the place this
  earns or loses credibility", "the single most important". Show what matters by giving it
  weight and space; don't label its importance.
- Editorializing about reader psychology — "people improve the layers they understand",
  "the thing nobody was looking at", what "people" overlook. Cut it.
- Assuming carryover context the reader doesn't have. The piece references something from
  the author's session, internal state, or a sibling artifact as if the reader already
  knows it — "complements the other two skills", "as we set up earlier", "building on the
  prior doc", "this pairs with the helper we made". A reader who arrives cold has none of
  that. Either explain the referenced thing well enough to stand alone, or cut the
  reference. Exception: genuinely well-known things (a named standard, a popular library,
  a widely cited paper) can be invoked by name without setup.

### 3. Symmetry and balance

- Two concepts framed as perfect "duals" that "multiply", with mirrored paragraph
  structure. Real relationships are usually lopsided; describe the actual one.
- Forced symmetry: every benefit paired with a cost, every mechanism with a hazard, every
  paragraph with a "but" turn. Some things are just upsides. Let them be.
- A suspiciously complete limitations section — evenly weighted sub-points, each mitigated,
  each cross-linked to another tension. Real limitations are uneven; some are bad and
  unmitigated. Weight them honestly and don't manufacture a mitigation for each.
- Flagging its own cleverness: "which is elegant", "applies recursively to itself". Delete.

### 4. Caveating

- Compulsive caveating — nearly every claim pre-softened or post-softened. Hedge only
  where the uncertainty is real and specific; state the rest plainly.
- Formulaic caveat shapes: "X, not Y", "a model, not a measurement", "an argument, not a
  proof", "a decision aid, not a proof". Drop the shape.
- Reflexive academic hedges: "to our knowledge", "to whatever depth the deployment
  supports". Remove unless the qualification carries real information.
- Hedged superlatives — reaching for "the most important / the hardest / the single most"
  and staying deniable elsewhere with "arguably / I think". Pick a defensible claim and
  make it without the superlative.
- Announcing restraint to take credit for it: "I'd rather flag it than overclaim." Just
  don't overclaim; don't narrate that you're not.
- "X dressed as Y" / "X pretending to be Y". Say what it is.

### 5. The humility/grandiosity split

- Humility and overclaim in one breath ("small and, I think, correct" next to a novel
  metric plus an NP-hardness gesture plus an architecture). Pick the honest register.
- Disclaimer-then-boast: "these all exist already" immediately followed by "novel to our
  knowledge". Resolve which is true and say that.
- Self-grading from inside the document: "the section that decides whether this is a real
  idea or a slogan." Remove. The document doesn't get to grade itself.
- Moralizing technical choices with "honest", "candid", "intellectual honesty",
  "pretending otherwise is dishonest". Make the choice; don't dress it as virtue.
- Staged smallness — "a toy example", "start coarse" — paired with claiming the small
  thing proves the thesis. Either it demonstrates the point or it illustrates it; don't
  inflate an illustration into a proof.
- Fake-provisional framing: "(you)" author tags, "to be argued with and rewritten", italic
  margin asides — over text that is fully polished, with no abandoned tangents and
  consistent terminology. If the draft is finished, write it as finished.

### 6. Word and punctuation level

- Overused words that signal machine prose when they recur. Not a hard banlist — most are
  fine once in the right place, and many have correct domain uses (see the don't-over-flag
  note at the end of this section). The tell is reaching for them by reflex. When one shows
  up, ask whether it carries information or just fills space; if it's filler, cut it or use
  the plain specific word.
  - *Candor/conviction fillers*: genuine, genuinely, honest, honestly, truly, really,
    clearly, obviously, undeniably, importantly, notably, interestingly, remarkably,
    fundamentally, essentially, meaningful. If it's true, state it; the adverb adds nothing.
  - *Inflated verbs*: delve, leverage, harness, utilize, showcase, underscore, underpin,
    highlight (as a verb), foster, cultivate, unlock, unleash, elevate, empower, orchestrate,
    streamline, galvanize, transcend, redefine, reinforce, embark, embrace, usher, navigate
    (figurative), fold in / folded in (when "merge", "add", or "combine" is meant). Prefer
    use, study, show, support, and the plain commonplace verb over the dressed-up one.
  - *Inflated adjectives*: crucial, pivotal, vital, key (adjective), robust (loose),
    seamless, comprehensive, powerful, intricate, nuanced, multifaceted, holistic, granular,
    profound, prominent, paramount, formidable, meticulous, unparalleled, unmatched,
    unrivaled, groundbreaking, revolutionary, game-changing, paradigm-shifting, tangible,
    ubiquitous. State the specific property instead.
  - *Grand abstractions*: landscape, ecosystem (figurative), realm, tapestry, testament,
    hallmark, paradigm, synergy, journey, odyssey, nexus, pinnacle, apogee, epitome, facet,
    spectrum, symphony, panorama, trajectory.
  - *Filler connectors and openers*: furthermore, moreover, additionally, "it is worth
    noting that", "it is important to note that", "in today's world". Cut, or use a plain
    connector.
  - Treat this as a starting set, not a closed one — new clichés appear; add what you see
    recurring. (Seeded from the nanxstats/llm-cliches word lists.)
- Vivid but content-free intensifiers: "apocalypse", "self-inflicted outage waiting for
  the first hiccup", "skyscraper next to huts". Replace with the actual magnitude.
- Em-dash appositive definitions every time a term is introduced. Vary: use a comma, a
  separate sentence, or a parenthetical occasionally.
- Paired mirrored parentheticals that restate the prior clause. Keep one statement.
- Italicizing single words for emphasis at a high rate. Reserve italics for genuine
  contrast.
- Folksy-vulnerability metaphors signaling candor: "soft underbelly", "soft spots", "the
  weak input". Name the actual weakness.
- Stacked concession-then-pivot connectives: "None of this is free, but...". Drop the
  ritual concession or make it carry real content.
- High em-dash density as the default pause. Use commas, periods, and parentheses too.
- Over-dependence on hyphenated compound modifiers — coining stacked nonce compounds as a
  reflex: "fake-provisional framing", "section-pointer outline", "point-proving numbers",
  "carryover-context tell", "reach-for-the-fancy-word". One or two are fine; a paragraph
  thick with them is a tell. Recast as a short phrase or relative clause ("an outline that
  points at sections", "numbers chosen to prove a point"). This is separate from em-dash
  density above — the hyphen itself, not the dash.
- Copula avoidance — "serves as", "stands as", "acts as" where "is" is meant. Use "is".
- Present-participle "fake depth" tails: a clause closing on ", highlighting...",
  ", underscoring...", ", reflecting...", ", showcasing..." that restates the sentence as
  significance. Cut the tail or make it a real, separate claim.
- Elegant variation — cycling synonyms for one recurring noun to avoid repeating it
  ("the model" → "the framework" → "the approach" → "the system" for the same thing).
  Repeat the one correct term; consistency reads as human here, not as monotony.
- Negative parallelism as a reflex: "not only X but Y", "it's not X, it's Y". Covered as a
  reframe in category 2; at the sentence level, just state Y.

**Don't over-flag.** Many words above have correct, non-cliché uses; leave those alone:
"statistically significant", a literal map/dictionary "key", "vital signs" in clinical
text, "regression" in the statistical sense, the "shape" of a distribution, "read/write"
as I/O, "robust" estimator, an actual "spectrum" or "trajectory" in physics. The target is
reflexive reach-for-the-fancy-word, not the word itself.

### 7. Thin content under formalism

- One equation restated in many metaphor costumes (rectangle, area, width/height,
  skyscraper-vs-huts, profile, spikes to shave). Explain it well once; cut the costume
  parade.
- Decorative formalism — notation, Greek symbols, NP-hardness gestures — followed by
  admitting the proof is missing ("To be completed", "an argument, not a proof"). Either
  do the formal work or drop the formal dressing and state the claim in prose.
- Suspiciously round, point-proving numbers and clean ratios ("five orders of magnitude",
  "~75,000", neat 10× factors). Use the real figure with its real uncertainty, or say it
  qualitatively.

### 8. Answer-shaping

- Prefacing an answer with a tallied count of its parts ("one miss, two partials", "I
  missed three", "fixed three things"). Give the parts directly. This applies to your own
  edit reports too.

## Quick scan checklist

When you have a draft, grep and eyeball for these high-signal markers:

| Marker | What it usually indicates |
|---|---|
| Three consecutive items with identical opening structure | Templated list — vary the openers |
| "is not ... it is" / "not X, but Y" recurring | Reframe reflex |
| "to our knowledge" / "arguably" / "I think" clustering | Compulsive hedging |
| Same thesis sentence in abstract + intro + conclusion | Restated novelty — keep one |
| Bolded "Section N does..." lines | Forecast outline — likely duplicated below |
| Lists of exactly three, repeatedly | Tricolon default |
| "elegant" / "recursively" / "honest" / "candid" | Self-flagging and moralizing |
| Round numbers with clean ratios | Point-proving figures |
| Em-dash on most sentences | Dash-as-default-pause |
| "complements the other..." / "as we set up" / "building on the prior" | Assumed carryover context the cold reader lacks |
| ", highlighting / underscoring / reflecting ..." sentence tails | Present-participle fake-depth restatement |
| "serves as" / "stands as" / "acts as" | Copula avoidance — should be "is" |
| Same referent called model, framework, approach, system in turn | Elegant variation — pick one term |
| "fold in" / "folded in" / "leverage" / "harness" / "delve" | Dressed-up verb for a commonplace one |
| Stacked coined hyphen-compounds (fake-provisional, point-proving) | Over-dependence on hyphenated modifiers |

## Common mistakes when applying this skill

- **Deleting content instead of restructuring.** The argument and evidence stay. You're
  changing how parallel items are built and removing self-commentary, not cutting the
  substance.
- **Swapping one slogan for another.** Removing "leaves on the table" and inserting "fails
  to address" is no improvement. Rewrite the sentence around the actual point.
- **Over-correcting into monotony.** Killing every tricolon and every em-dash produces its
  own flat pattern. The goal is uneven, human variation, not a new uniform rule.
- **Fixing the first instance only.** These are document-scale habits. The third related-work
  entry repeats the mold even after you fix the first.
- **Reporting your edits with a tally.** See category 8 — applies to you.
