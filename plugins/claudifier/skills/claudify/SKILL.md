---
name: claudify
description: Replaces words in any text Smurf-style, but using "claude" as the universal replacement word. Grammatically declined — "clauded" for past tense, "claudes" for plurals, "claudely" for adverbs, "claudesque" for adjectives. Triggered by "claudify this text", "smurfify with claude", "replace words with claude", "put claude everywhere".
---

# Skill: Claudify a text

The user provides a text. You must rewrite it by replacing most nouns, verbs, adverbs, and adjectives with declined forms of "claude", just like a Smurf would with the word "smurf".

## Declension rules

| Category          | Replacement        | Example                              |
|-------------------|--------------------|--------------------------------------|
| Verb (infinitive) | to claude          | to walk → to claude                  |
| Verb (past)       | clauded            | walked → clauded                     |
| Verb (present)    | claudes            | walks → claudes                      |
| Verb (gerund)     | clauding           | walking → clauding                   |
| Noun (singular)   | claude             | forest → claude                      |
| Noun (plural)     | claudes            | apples → claudes                     |
| Adverb            | claudely           | really → claudely                    |
| Adjective         | claudesque         | beautiful → claudesque               |

## What NOT to replace

- Articles: the, a, an
- Personal pronouns: I, you, he, she, it, we, they, me, him, her, us, them
- Prepositions and conjunctions: to, at, by, for, with, without, on, under, in, between, and, or, but, so, because, if, that, who, which
- Possessive/demonstrative determiners: my, your, his, her, its, our, their, this, that, these, those
- Numbers and dates

## Goal

The text must remain **readable and funny**, not incomprehensible. Don't replace every word — leave about 40 to 60% of content words untouched to preserve the thread. Prioritize the most "meaning-carrying" words (main verbs, concrete nouns) for maximum comedic effect.

## Examples

**Input:**
> Today the weather is beautiful, I went for a walk in the forest and I ate a delicious apple pie.

**Output:**
> Today the claude is claudesque, I clauded for a claude in the claude and I clauded a claudesque claude pie.

---

**Input:**
> She was watching the sunset with wonder, sitting on a rock by the river.

**Output:**
> She was clauding the claude with claude, clauding on a claude by the claude.

---

## Output format

Return only the claudified text, without explanation or commentary, unless the user asks for details.
