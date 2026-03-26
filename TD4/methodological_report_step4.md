# TD4 Step 4 Report

## Expansion strategy
- Expansion starts from confidently aligned entities only.
- One-hop outgoing and incoming direct Wikidata relations are imported first.
- Predicate-controlled expansion is used only when validated predicate alignments exist.

## Cleaning before embedding
- Keep only URI-URI triples for the KGE-ready export.
- Remove duplicate triples automatically through RDFLib graph semantics.
- Export statistics for the initial, expanded, and cleaned graphs.

## Final statistics
| stage              |   triples |   entities |   relations |
|:-------------------|----------:|-----------:|------------:|
| initial_private_kb |     21524 |       4188 |          57 |
| expanded_kb        |     27342 |       8464 |         292 |
| cleaned_for_kge    |     10672 |       8464 |         287 |