# Integration 9A — Query Suite Notes

## Q1 — Authors at NeurIPS

**Intent:** Find every distinct author who has published at least one paper at the NeurIPS venue.

**Result:** 14 authors found, including `:author-hinton`, `:author-bengio`, `:author-lecun`, `:author-vaswani`, and `:author-sutskever`.

## Q2 — Papers per topic

**Intent:** Calculate the total volume of published papers grouped by research topic across the dataset.

**Result:** 25 topic counts returned, such as `:topic-machine-learning` (18), `:topic-computer-vision` (14), `:topic-nlp` (12), `:topic-reinforcement-learning` (9), and `:topic-robotics` (6).

## Q3 — Canonical coauthor pairs

**Intent:** Retrieve all unique, undirected coauthor collaboration pairs in canonical lexicographical order to eliminate duplicate bidirectional pairings.

**Result:** 42 unique canonical coauthor pairs, including (`:author-bengio`, `:author-goodfellow`), (`:author-hinton`, `:author-sutskever`), (`:author-lecun`, `:author-bengio`), (`:author-vaswani`, `:author-shazeer`), and (`:author-silver`, `:author-hassabis`).

## Q4 — Papers and DOIs

**Intent:** List all papers in the knowledge graph while optionally retrieving their Digital Object Identifiers (DOIs) without dropping papers that lack one.

**Result:** 80 paper records returned, including `:paper-001` (`"10.1000/182"`), `:paper-002` (`"10.1000/183"`), `:paper-003` (unbound), `:paper-004` (`"10.1000/185"`), and `:paper-005` (unbound).

## Q5 — Prolific authors (ASK)

**Intent:** Determine if the publications dataset contains at least one author who has written more than 10 papers.

**Result:** `true`

## Q6 — 2023 papers with authors (CONSTRUCT)

**Intent:** Construct a sub-graph of `:authoredBy` triples strictly for papers published in the year 2023.

**Result:** 28 constructed triples emitted in total.

## Q7 — Top 5 most-cited

**Intent:** Retrieve the top 5 papers ranked by their literal citation count in descending order.

**Result:** 5 paper rows returned: `:paper-attention-is-all-you-need` (95400), `:paper-deep-residual-learning` (87200), `:paper-adam-optimizer` (62100), `:paper-generative-adversarial-nets` (51300), and `:paper-dropout-regularization` (34200).

## Q8 — "Hinton" via SKOS

**Intent:** Retrieve all author resources whose canonical name or alternative name variant matches "Hinton" using SKOS label property paths.

**Result:** 1 author returned (`:author-geoffrey-hinton`) matched via SKOS properties.