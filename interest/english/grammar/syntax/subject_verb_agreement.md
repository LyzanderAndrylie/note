# Subject–Verb and Number Agreement in Academic Writing

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 26, 2026               |
| Last Updated  | Dec 13, 2026               |

## References

- [10_articles_and_nouns.md](../../books/english-grammar-in-use/10_articles_and_nouns.md): Unit 79 (singular and plural nouns) and Unit 80 (singular noun adjuncts) from _English Grammar in Use_
- [single_vs_repeated_the.md](../articles/single_vs_repeated_the.md): Singular vs. plural verb agreement with coordinated `the` phrases

## Description

Subject–verb and number agreement in formal prose most often breaks down across linking-verb definitions, numbered ranges, classical Latin plurals, compound subjects, and introductory prepositional phrases mistaken for subjects.

## Concepts

### 1. Match number across linking verbs, math definitions, and categorization phrases

- **Plural subject vs. singular predicate noun**: keep subject and complement aligned in number (or switch to an active verb):
  - Singular–singular: _"**An SAE is an unsupervised method** for discovering features."_
  - Plural–plural: _"**Sparse autoencoders (SAEs) are unsupervised methods** for discovering features."_
  - Active verb: _"**SAEs provide an unsupervised approach** to discovering features."_ (avoid _SAEs are an unsupervised method_)
- **Mathematical symbols and sets**: match the noun to the symbol's type:
  - Vector symbol: _"where $\mathbf{h}$ **denotes the intermediate activation vector**"_ (not _is the intermediate activations_)
  - Set symbol: _"$\mathcal{T}_K \subseteq \{0, \ldots, n-1\}$ **is the set of indices** of the top-$k$ values"_ (not _is the indices_)
- **Categorization expressions (`a type / kind / class of`)**: take a **singular** noun:
  - _"…are **a type of HFL**"_ or _"…**belong to HFLs**"_ (not _a type of HFLs_)

### 2. Treat numbered ranges and compound subjects as plural (but keep noun adjuncts singular)

- **Numbered ranges** refer to multiple items and take plural nouns and verbs:
  - _"**Figures 1–3 show** the distribution…"_ (not _Figures 1–3 shows_)
  - _"…in earlier layers (e.g., **layers 0–1**)…"_ (not _layer 0–1_)
- **Compound subjects joined by `and`** take a plural verb:
  - _"The configuration of the models and their training process **are described** below."_ (not _is described_)

> [!NOTE]
> When a noun modifies another noun as a **noun adjunct**, keep the modifier singular even when counting multiple items: write _"Language-Specific **Feature** Counts"_ (not _Features Counts_).

### 3. Distinguish classical and Latin singular vs. plural forms

| Singular       | Plural                  | Common Pitfall                  | Correct Academic Usage                                    |
| :------------- | :---------------------- | :------------------------------ | :-------------------------------------------------------- |
| **corpus**     | **corpora**             | _the entire corpora_            | _the entire corpus_ / _across all corpora_                |
| **criterion**  | **criteria**            | _a criteria_                    | _a criterion_ / _these criteria_                          |
| **phenomenon** | **phenomena**           | _this phenomena_                | _this phenomenon_ / _these phenomena_                     |
| **matrix**     | **matrices**            | _matrixes_                      | _matrices_                                                |
| **index**      | **indices** / _indexes_ | _the index of top-k values_     | _the indices of the top-$k$ values_                       |
| **datum**      | **data**                | _this data show_ (mixed number) | _these data show_ (formal plural) or _this dataset shows_ |

### 4. Never use an introductory prepositional phrase as the grammatical subject

An opening prepositional phrase (`In…`, `During…`, `Across…`) sets location or context — it cannot act as the subject of the main verb:

- General: _"**In the first chapter, the author introduces** the main thesis."_ (not _In the first chapter introduces_)
- Technical:
  - Drop the preposition: _"**The earlier layers (layers 0–5) primarily focus on** fundamental building blocks."_
  - Or supply a subject: _"**In the earlier layers (layers 0–5), the model primarily focuses on** fundamental building blocks."_

| Incorrect                                                | Correct                                                  | Why                                                                      |
| :------------------------------------------------------- | :------------------------------------------------------- | :----------------------------------------------------------------------- |
| _SAEs are an unsupervised method…_                       | _SAEs are unsupervised methods…_                         | Match plural subject (`SAEs`) with plural complement                     |
| _Figures 1–3 shows the trend._                           | _Figures 1–3 show the trend._                            | A multi-figure range is plural                                           |
| _In earlier layers focus on basic patterns._             | _The earlier layers focus on basic patterns._            | A prepositional phrase cannot serve as grammatical subject               |
| _This phenomena was observed across the entire corpora._ | _This phenomenon was observed across the entire corpus._ | `phenomenon` and `corpus` are singular; `phenomena`/`corpora` are plural |
