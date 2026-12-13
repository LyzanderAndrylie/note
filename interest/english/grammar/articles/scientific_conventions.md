# Article and Determiner Conventions in Scientific Writing

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 26, 2026               |
| Last Updated  | Dec 13, 2026               |

## References

- [10_articles_and_nouns.md](../../books/english-grammar-in-use/10_articles_and_nouns.md): Units 69–76 (countable/uncountable nouns, `a/an`, and `the`) from _English Grammar in Use_
- [11_pronouns_and_determiners.md](../../books/english-grammar-in-use/11_pronouns_and_determiners.md): Unit 87 (`few` vs. `a few`) from _English Grammar in Use_
- [13_adjectives_and_adverbs.md](../../books/english-grammar-in-use/13_adjectives_and_adverbs.md): Unit 99 (adjective ordering) from _English Grammar in Use_
- [single_vs_repeated_the.md](./single_vs_repeated_the.md): Parallel definite articles in coordinated noun phrases
- [academic_register.md](../../writing/academic_register.md): Formal register and lexical precision in research prose

## Description

Determiners (`a`, `an`, `the`) signal countability and specificity in technical and academic prose. Missing determiners on singular countable nouns, adding `a/an` to abstract processes, and misusing `few` vs. `a few` are among the most common errors in research writing.

## Concepts

### 1. Distinguish `few`, `a few`, and `only a few`

- **`few`** (no `a`) — emphasizes scarcity or near-absence (negative connotation, "almost none"):
  - _"Few studies have investigated multilingual interpretability."_
- **`a few`** — refers to a small number (neutral/positive connotation, "some"):
  - _"A few studies have investigated multilingual interpretability."_
- **`only a few`** — emphasizes small quantity and **always requires `a`**:
  - General: _"Only a few participants completed the follow-up survey."_ (not _only few participants_)
  - Technical: _"Only a few studies have explored language-agnostic features."_ (not _only few studies_)

### 2. Singular countable nouns always require a determiner

Singular countable nouns (_method_, _approach_, _function_, _model_, _matrix_, _layer_, _study_) cannot stand bare without an article, possessive, or demonstrative:

- **Specific / named method → `the`**:
  - General: _"We followed **the** protocol proposed by Smith."_
  - Technical: _"By adapting **the** language activation probability entropy (LAPE) method…"_ / _"retaining only the $k$ largest values in **the** SAE activations…"_
- **Generic instance → `a/an`** (and keep the countable head noun explicit):
  - General: _"The team proposed **a** practical alternative."_
  - Technical: _"…by replacing standard ReLU with **a** discontinuous activation **function**…"_ (not _a discontinuous activation_ without head noun)

### 3. Drop `a/an` before uncountable abstract process nouns

Abstract verbal nouns denoting ongoing processes (_processing_, _inference_, _generalization_, _learning_, _training_) do not take an indefinite article:

- **General process → zero article**:
  - General: _"Consistent practice improves **language learning**."_
  - Technical: _"A consistent pattern across languages is **hierarchical processing** of linguistic information."_ (not _a hierarchical processing_)
- **Specific instance → `the`**:
  - _"…is **the hierarchical processing** of linguistic information in middle layers."_

### 4. Keep coordinated articles parallel and put numerals before adjectives

- **Parallel articles in `both… and` / `from… to`**:
  - Match article structure on both sides unless the phrase forms a single range.
  - Balanced `both… and`: _"…influence **both the perplexity and the language output** of LLMs."_ (not _both perplexity and language output_)
  - Single range `from… to`: _"…concentrated in **the early to middle layers**…"_ (not _the early to the middle layers_)
- **Cardinal numeral before descriptive adjective**:
  - Cardinal numbers (_three_, _15_) always precede participles and adjectives (_analyzed_, _evaluated_, _observed_).
  - General: _"**the three observed patterns**"_ (not _the observed three patterns_)
  - Technical: _"**the 15 analyzed languages**"_ (not _the analyzed 15 languages_)

| Incorrect                        | Correct                       | Why                                                   |
| :------------------------------- | :---------------------------- | :---------------------------------------------------- |
| _only few studies_               | _only a few studies_          | `only` pairs with `a few`, never bare `few`           |
| _by adapting LAPE method_        | _by adapting the LAPE method_ | Singular countable noun (`method`) needs a determiner |
| _a hierarchical processing_      | _hierarchical processing_     | Uncountable process noun rejects `a/an`               |
| _the early to the middle layers_ | _the early to middle layers_  | Single continuous range shares one leading `the`      |
| _the analyzed 15 languages_      | _the 15 analyzed languages_   | Cardinal numerals precede descriptive adjectives      |
