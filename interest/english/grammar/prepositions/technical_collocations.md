# Technical Prepositions, Collocations, and Mathematical Syntax

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 26, 2026               |
| Last Updated  | Dec 13, 2026               |

## References

- [13_adjectives_and_adverbs.md](../../books/english-grammar-in-use/13_adjectives_and_adverbs.md): Units 105–107 (comparatives with `than`) from _English Grammar in Use_
- [15_prepositions.md](../../books/english-grammar-in-use/15_prepositions.md): Units 129–136 (noun, adjective, and verb preposition collocations) from _English Grammar in Use_
- [in_which.md](../clauses/in_which.md): Pairing the right preposition with `which`
- [that_those_of_comparisons.md](../syntax/that_those_of_comparisons.md): Parallel comparison structures (`that of` / `those of`)
- [academic_register.md](../../writing/academic_register.md): Formal academic verbs and quantitative collocations

## Description

Mathematical operations, quantitative comparisons, and technical descriptions require strict preposition and verb collocations — casual pairings like _multiply with_ or _sparser compared to_ are non-standard in formal prose.

## Concepts

### 1. Multiply and divide X `by` Y (reserve `with` for symmetric operations)

- **Multiplication & division → `by`**:
  - General: _"Multiply the total cost **by** the tax rate."_
  - Technical: _"…multiplying the intermediate activations $\mathbf{h}^i$ **by** $\mathbf{W}_U$…"_ (not _with $\mathbf{W}_U$_)

> [!TIP]
> Use **`with`** for symmetric operations such as dot products or convolutions:
>
> - _"Computing the inner product of $\mathbf{a}$ **with** $\mathbf{b}$…"_
> - _"Convolving the signal **with** a Gaussian kernel…"_

### 2. Pair comparatives (`-er` / `more` / `less`) with `than`, not `compared to`

When an adjective is already comparative, adding `compared to` is redundant — use **`than`**:

- **With comparative adjective → `than`**:
  - General: _"The new model is **faster than** the baseline."_ (not _faster compared to_)
  - Technical: _"SAE activations are **sparser than** FFN activations."_ / _"…observe **larger PPL changes than** the baseline."_
- **When `compared to / with` is valid** (no competing `-er` / `more` + `than`):
  - Introductory modifier: _"**Compared to FFN activations**, SAE activations exhibit lower density."_
  - With _different_ / non-comparative noun: _"Intervention in English exhibits different behavior **compared to that in** other languages."_

### 3. Use exact prepositions for indices, pairwise relations, ranges, and results

- **Indices & attributes → `with`** (not `of` when the index does not possess the value):
  - _"selecting the index **with** the highest score"_ (not _index of the highest score_)
- **Pairwise relations → `pairwise` or `with one another`**:
  - _"high **pairwise** similarity scores"_ / _"high similarity scores **with one another**"_ (not _similarity scores to each other_)
- **Spanning ranges → `across X–Y` or `from X to Y`**:
  - _"applied **across layers 3–13**"_ or _"applied **from layer 3 to 13**"_ (not _from layers 3–13_)
- **Model / dataset associations → explicit `for` or `from`**:
  - _"Text generation results **for** Llama 3.2 1B"_ / _"Text generation results **from** Llama 3.2 1B"_

### 4. Prefer `other than` / `different from`, and replace clunky `perform + gerund`

- **Exclusion & difference**:
  - Formal prose prefers **`other than`** or **`different from`** over `different than` before a simple noun phrase:
  - _"…from a language **other than** English."_ / _"…from a language **different from** English."_
- **Direct action verbs instead of `perform + gerund`**:
  - `perform` cannot govern a bare gerund phrase — use the direct verb or a nominalized `of`-phrase:
  - Direct: _"We **steer** language-specific features…"_
  - Nominalized: _"We **perform steering of** language-specific features…"_

| Incorrect                                        | Correct                                               | Why                                                     |
| :----------------------------------------------- | :---------------------------------------------------- | :------------------------------------------------------ |
| _multiplying features with $\mathbf{W}_U$_       | _multiplying features by $\mathbf{W}_U$_              | Arithmetic multiplication/division always governs `by`  |
| _sparser compared to FFN activations_            | _sparser than FFN activations_                        | Comparatives (`-er`/`more`) pair with `than`            |
| _applied from layers 3–13_                       | _applied across layers 3–13_ / _from layer 3 to 13_   | `from` requires `to`, not a dash range                  |
| _from a different language than English_         | _from a language other than / different from English_ | Formal English prefers `other than` or `different from` |
| _We perform steering language-specific features_ | _We steer language-specific features_                 | `perform` cannot govern a bare gerund directly          |
