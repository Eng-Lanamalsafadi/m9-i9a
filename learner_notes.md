# Integration 9A — Query Suite Notes

Fill in one section per query (Q1–Q8) with:
- **Intent:** one sentence stating what the query answers in business terms.
- **Result:** the first 5 rows (or triple count for CONSTRUCT, boolean for ASK).

---

## Q1 — Authors at NeurIPS

**Intent:** Identify all distinct researchers who have successfully published at least one paper at the NeurIPS conference venue.

**Result:**
| ?author |
| :--- |
| `http://aispire.example.org/publications/author000` |
| `http://aispire.example.org/publications/author001` |
| `http://aispire.example.org/publications/author100` |
| `http://aispire.example.org/publications/author004` |
| `http://aispire.example.org/publications/author111` |

## Q2 — Papers per topic

**Intent:** Compute the total volume of academic literature classified under each individual research topic to determine domain density.

**Result:**
| ?topic | ?n |
| :--- | :--- |
| `http://aispire.example.org/publications/topic_interpretability` | `2` |
| `http://aispire.example.org/publications/topic_summarization` | `3` |
| `http://aispire.example.org/publications/topic_recommender-systems` | `2` |
| `http://aispire.example.org/publications/topic_self-supervised` | `5` |
| `http://aispire.example.org/publications/topic_attention` | `1` |

## Q3 — Canonical coauthor pairs

**Intent:** Generate a deduplicated, alphabetically ordered registry of unique coauthorship collaborations to capture distinct peer partnerships exactly once.

**Result:**
| ?a | ?b |
| :--- | :--- |
| `http://aispire.example.org/publications/author000` | `http://aispire.example.org/publications/author001` |
| `http://aispire.example.org/publications/author000` | `http://aispire.example.org/publications/author100` |
| `http://aispire.example.org/publications/author000` | `http://aispire.example.org/publications/author004` |
| `http://aispire.example.org/publications/author000` | `http://aispire.example.org/publications/author111` |
| `http://aispire.example.org/publications/author000` | `http://aispire.example.org/publications/author039` |

## Q4 — Papers and DOIs

**Intent:** Provide a comprehensive index of all tracking papers along with their DOIs, ensuring that publications missing a registered DOI are still included in the overview.

**Result:**
| ?paper | ?doi |
| :--- | :--- |
| `http://aispire.example.org/publications/paper000` | `10.1000/p000` |
| `http://aispire.example.org/publications/paper001` | UNBOUND |
| `http://aispire.example.org/publications/paper002` | UNBOUND |
| `http://aispire.example.org/publications/paper003` | `10.1000/p003` |
| `http://aispire.example.org/publications/paper004` | UNBOUND |

## Q5 — Prolific authors (ASK)

**Intent:** Assess the knowledge graph to determine if any individual author meets or exceeds the high-volume productivity benchmark of publishing more than 10 papers.

**Result:** `TRUE`

## Q6 — 2023 papers with authors (CONSTRUCT)

**Intent:** Assemble a dedicated, standalone subgraph that explicitly maps academic papers published in the year 2023 directly to their respective authors.

**Result:** 15 triples emitted.

## Q7 — Top 5 most-cited

**Intent:** Extract and rank the top five most influential publications based strictly on their total recorded baseline citation counts in descending order.

**Result:**
| ?paper | ?cc |
| :--- | :--- |
| `http://aispire.example.org/publications/paper063` | `485` |
| `http://aispire.example.org/publications/paper043` | `475` |
| `http://aispire.example.org/publications/paper004` | `473` |
| `http://aispire.example.org/publications/paper007` | `470` |
| `http://aispire.example.org/publications/paper048` | `470` |

## Q8 — "Hinton" via SKOS

**Intent:** Retrieve the canonical URI identifier for any author named "Hinton" by cross-referencing both their standard preferred labels and alternative alias variations.

**Result:**
| ?author |
| :--- |
| `http://aispire.example.org/publications/author000` |
| `http://aispire.example.org/publications/author007` |