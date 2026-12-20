# Good Practices for AI-Assisted Data Workflows

[Português](README.md) · **English**

Rules and prompts for using generative AI (such as Claude) in research data workflows, with one
core rule: **the AI flags, a person decides**.

## Why this repository

AI tools can read spreadsheets, forms, e-mails and images, which speeds up data preparation a lot.
The risk is that automation edits the source, hides errors or exposes personal data. The rules
below make sure speed does not cost reliability.

## Governance rules

1. **Read-only source**: original spreadsheets and forms are never edited. Changes go to copies
   or new versions (`_v2`, `_v3`).
2. **Human in the loop**: the AI lists inconsistencies and proposes; nothing is written without approval.
3. **Traceability**: every transcribed value points back to its origin (image, form or survey).
4. **Flag, don't delete**: problem rows get a status (open, clarified, approved, redo).
   Nothing is silently removed.
5. **Personal data protected**: tax IDs, phone numbers and names are redacted before any report.
   Sample code: [pii-redaction-ocr](https://github.com/ValeskaTorres/pii-redaction-ocr).
6. **Explicit rules**: exclusions and tie-breakers (e.g. "latest submission wins") are written down
   and applied the same way every time.

## Workflow pattern

```
source (read-only) ──► AI reads and compares ──► list of open items ──► person approves
                                                                          │
                       copy or new version ◄── write with a review flag ◄─┘
```

## Prompts

Ready-to-adapt versions:

| Prompt | Use |
|---|---|
| [Consistency review](prompts/en/consistency-review.md) | 8 checks on a form response before reporting |
| [Neutral observation](prompts/en/neutral-observation.md) | Turn an inconsistency into a one-line note, with no names |
| [Source-ranked filling](prompts/en/source-ranked-filling.md) | Fill missing values from ranked sources, with approval |

## Tools

Claude (skills, Projects and connectors) · Google Sheets · Python

## What I learned

I learned that AI speeds up data preparation a lot, but it is only reliable when there are clear rules about what it can and cannot do. Keeping the source read-only, requiring approval before any write and recording where each value came from became my way of working with AI. Writing prompts is also organizing information: the more explicit the instruction, the more predictable the result.
