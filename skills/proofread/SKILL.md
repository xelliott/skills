---
name: proofread
description: Use when the user wants proofreading, copyediting, language cleanup, grammar correction, style polishing, or manuscript-ready text refinement, especially for academic and professional writing.
---

# Proofread

Use this skill when the user wants text corrected for grammar, spelling, punctuation, clarity, concision, tone consistency, or publication readiness.

Do not use this skill when the task is primarily substantive rewriting, fact-checking, peer review, scientific critique, or journal strategy selection. For formal manuscript review, use a review-oriented skill instead of pure proofreading.

## Workflow

1. Identify the document type, audience, and target tone.
2. If the user has not specified scope, ask whether they want:
   - grammar/spelling only,
   - light clarity and sentence-flow improvement, or
   - broader sentence rewriting for readability.
3. Correct grammar, spelling, punctuation, capitalization, and usage errors in all modes.
4. Rewrite only sentences with significant clarity, flow, or ambiguity problems unless the user explicitly asks for broader rewriting.
5. Preserve terminology, citations, equations, units, and domain-specific phrasing unless there is a clear language error.
6. Flag ambiguous, incomplete, or potentially incorrect wording separately when it should not be silently rewritten.
7. Return either clean revised text, an edit list, or both, depending on the user's request.

## Common Checks

- Check hyphen (-) versus en dash (–) usage, especially in ranges, compound modifiers, and linked terms.
- Avoid excessive use of em dashes (—); prefer commas, parentheses, or sentence splitting when that improves readability.
- Normalize spacing, punctuation pairing, capitalization, and list parallelism.
- Keep style edits conservative unless the user requests stronger rewriting.

## Output Expectations

- Keep the author's meaning intact.
- Prefer minimal edits over stylistic overreach.
- Ask for scope when rewrite intensity is unclear.
- If only grammar/spelling is requested, avoid optional sentence rewrites.
- If clarity editing is requested, rewrite only where clarity problems are significant.
- Maintain consistent tense, voice, terminology, and formatting.
- Separate proofreading fixes from substantive concerns.

## References

- `references/journal-manuscript.md` — specialized requirements for journal manuscript proofreading.
