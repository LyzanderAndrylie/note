# Sentence Structure, Modifiers, and Clause Integrity

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 26, 2026               |
| Last Updated  | Dec 13, 2026               |

## References

- [12_relative_clauses.md](../../books/english-grammar-in-use/12_relative_clauses.md): Units 92–97 (relative clauses and `-ing` / `-ed` clauses) from _English Grammar in Use_
- [participial_clause.md](../clauses/participial_clause.md): Participial clause forms and the shared-subject rule
- [but_that.md](../clauses/but_that.md): Parallel finite subordinate clauses
- [that_those_of_comparisons.md](./that_those_of_comparisons.md): Ensuring logical parallel comparisons (`that of` / `those of`)

## Description

Clear academic and formal sentences require complete finite verbs inside subordinate clauses, modifiers anchored directly to their logical referent, valid passive participles, and consistent tense and modality across linked clauses.

## Concepts

### 1. Subordinate conjunctions require a finite verb, not a bare participle

Clauses introduced by subordinate conjunctions (_as_, _because_, _since_, _although_) must contain a **finite (tensed) verb** rather than a bare `-ing` participle:

- General: _"We selected this venue **because it accommodates** 200 guests."_ (not _because it accommodating_)
- Technical: _"We adopt Llama 3.2 1B due to its multilingual capabilities, **as it explicitly supports** eight languages."_ (not _as it explicitly supporting_)

### 2. Attach participial and relative modifiers directly to their logical referent

- **Dangling participial modifiers**: an attached `-ing` clause modifies the nearest subject/noun phrase — if that noun cannot perform the action, convert to a full clause with an explicit subject (see [participial_clause.md](../clauses/participial_clause.md)):
  - Faulty: _"We adopt Llama 3.2 1B due to its multilingual capabilities, **explicitly supporting** eight languages."_ (capabilities do not support languages — the model does)
  - Fixed: _"We adopt Llama 3.2 1B due to its multilingual capabilities, **as the model explicitly supports** eight languages."_
- **Misplaced relative clauses (`which` / `who`)**: place the relative clause right after the noun it actually modifies:
  - Faulty: _"…presenting these contexts **to LLMs with predefined instructions, which generate** an explanation."_ (attaches _which generate_ to _instructions_ instead of _LLMs_)
  - Fixed: _"…presenting these contexts **along with predefined instructions to LLMs, which generate** an explanation."_

### 3. Intransitive verbs cannot act as passive pre-nominal participles

Because intransitive verbs take no direct object (you _intervene in_ something, not _intervene_ something), their past participles cannot modify a noun as passive adjectives:

- Use a transitive synonym: _"**the targeted language**"_
- Or keep the required preposition post-nominally: _"**the language intervened in**"_ (never _the intervened language_)

### 4. Use non-restrictive `, which` for uniquely identified items and keep clauses aligned

- **Restrictive `that` vs. non-restrictive `, which`**:
  - Use **`that`** (no comma) to narrow down one item out of many.
  - Use **`, which`** (with comma) to add extra info about an already uniquely named or numbered item (e.g., _"feature 32154 in layer 8\**, which\** is strongly active for Bulgarian morphemes"_ — not _that is strongly active_).
- **Consistent tense and modality across linked clauses**:
  - Match indicative/modal strength: _"…activating features **has** minimal impact on the target language, but **can** significantly disrupt other languages."_ (not indicative _has_ paired with hypothetical _could_)
  - Match reporting tenses: _"…shallower features **are associated** with generic tokens, while deeper features **promote** language-specific vocabulary."_ (not _are associated_ paired with past _promoted_)
- **Logical parallel comparisons**: always compare equivalent categories (e.g., _behavior compared to **that in** other languages_); see [that_those_of_comparisons.md](./that_those_of_comparisons.md) for rules and alternatives.

| Incorrect                                                   | Correct                                                    | Why                                                      |
| :---------------------------------------------------------- | :--------------------------------------------------------- | :------------------------------------------------------- |
| _…as it explicitly supporting eight languages._             | _…as it explicitly supports eight languages._              | Subordinate conjunction (`as`) requires a finite verb    |
| _…minimal impact on the intervened language._               | _…minimal impact on the targeted language._                | Intransitive `intervene` cannot form a passive adjective |
| _…feature 32154 in layer 8 that is strongly active…_        | _…feature 32154 in layer 8, which is strongly active…_     | Uniquely identified item takes non-restrictive `, which` |
| _…features are associated with X, while deeper promoted Y._ | _…features are associated with X, while deeper promote Y._ | Keep parallel clauses in the same tense                  |
