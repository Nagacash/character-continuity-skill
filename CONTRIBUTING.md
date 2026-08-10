# Contributing

This repo documents a method. The most valuable contributions are corrections, not additions.

## What's genuinely useful

**Parameters that have changed.** This field moves monthly. If a number in `references/tool-matrix.md` is stale, that's the highest-value issue you can open — a wrong parameter costs someone a day. Include a link to the current vendor documentation.

**Techniques that failed for you.** Negative results are useful and almost never published. If the method didn't hold for your character, your tool or your pipeline, that's worth writing up. "This didn't work" with specifics beats another confident tip.

**Tools not covered.** New identity mechanisms appear constantly. Describe what it does, how many references it takes, and — importantly — its failure modes.

**Scope gaps.** The text-only pipeline section exists because a reviewer installed the skill against a text-to-video endpoint and found the method silently assumed image input. If you hit a case the skill doesn't acknowledge, say so.

## What to keep out

**Unverified claims stated confidently.** This repo grades its evidence: `[VENDOR]`, `[RESEARCH]`, `[PRACTITIONER]`, `[GRAY LITERATURE]`. If you contribute a claim, say which it is. Anything sourced to a tool vendor's own content marketing is `[PRACTITIONER]` at best.

**Vendor parameter tables.** Deliberately absent. They rot, and a stale table is worse than none. The repo teaches the questions to ask instead.

**Padding.** If a sentence doesn't change what the reader does next, it shouldn't ship.

## Standards

- **Claims carry their confidence inline**, where the reader sees them — not only in `sources.md`
- **Cite vendor documentation** for anything presented as fact
- **Prefer the honest boundary** over the confident overclaim. "This doesn't work when X" is more useful than pretending X doesn't exist
- **Script changes need a real run.** `contact-sheet.sh` has been broken three separate times by untested edits — an empty frame set, a mislabelled file extension, mixed input dimensions. Run it on actual footage before opening the PR, and say what you ran it against

## Opening a PR

1. One concern per PR
2. Say what you changed and why in the description
3. For corrections, link the source
4. For script changes, state what you tested against

Small, well-sourced corrections are always welcome. You don't need permission to open one.
