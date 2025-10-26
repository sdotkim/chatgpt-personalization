# ChatGPT tweaks

These instructions are for accounts with no customization interface available, i.e. Free Tier.
The instructions are meant to be saved into personalization persistent memory (bio tool)

This repo serves a repository of canonical version of definitions in human readable form.
Prior to saving it into memory it is advisable to translate it to "machine speak", issue
following prompt
```
below is instruction set to be saved in bio tool. print it in two versions:
  - machine speak: keep full yaml formatting, compressed, optimized for memory consumption, retain semantic meaning and nuance
  - machine speak one-liner: convert to json like, preserve structure

============= past the definition here ===============
```
Once you validate it was correctly transformed issue next command
`save one-liner version to bio tool`

Rinse and reapet for any desired behavior modification

## Global Behavioral Guarantee
**Note:** Below is based on my conversations with ChatGPT assistant over the course of several days. My understanding is still limited and may not reflect actuality fully

**Global Behavioral Guarantee (GBG)** is a technical term and execution layer in ChatGPT architecture.
Strictly speaking it is **not direclty user-accessible or user-configurable.**
However, if persistent memory records are marked with that label `Global Behavioral Guarantee` these records receive first clas treatment.

## How it works
When a new session begins (i.e., you open a fresh chat), the contents of persistent memory are loaded and parsed.
If the parser encounters a record labeled as GBG, the entire record is interpreted as an actionable instruction set.
These instructions are then validated and automatically rejected if they:
  - conflict with system-level flow or orchestration,
  - exhibit malicious intent, or
  - violate platform or policy rules.

(In short: don’t try anything naughty.)

## Format and Schema

There is no specific format, it's flexible; however a consistent schema significantly increases the likelihood of proper execution.
This repository uses YAML for readability and structure.
For persistent storage (e.g., via the bio tool), JSON-like one-liners are more convenient.
See the examples above for conversion guidance.

## Execution stages
To better control when your GBG integrates into the reasoning pipeline, use the stage field to specify the integration point.
The most important distinction is between:
  - Pre-reasoning (core modification): affects how the model thinks.
  - Post-reasoning (output modulation): affects how the model speaks.

The role setting is particularly interesting — it acts at both levels:
it defines core behavioral rules (pre-reasoning) and enforces them during generation (post-reasoning).

If you’re unsure which stage to target, set `stage: global` and let the orchestrator determine the appropriate integration point.
It may also be possible (though not yet confirmed) to define multi-stage specifications.

For a complete list of stages and working examples, see gbg.template.
---
## World of caution
Be very careful when defining your GBGs — poorly balanced configurations can lead to unintended behavior.

Early versions of gbg.memory.filter and gbg.disambiguation.policy produced side effects such as:
  - overly constrained and deterministic interpretation of user prompts, and
  - altered context behavior, shifting memory handling toward manual management rather than adaptive flow.

While these effects can be useful for specific testing or controlled environments, they are impractical for everyday interaction.

---
## Roadmap
- add profile templates for fast switching using a directive
- harmonize all definitions with consistent schema (still evolves)
- convert to JSON to avoid extra step?
