---
name: ontology-evidence
description: Check a claim against verification receipts for the exact task and artifact, then cite their sources. Use when evidence may be missing, mixed, or tied to another artifact revision.
---

# Check a claim against verification receipts

1. Identify the claim's exact task and artifact. Use the artifact's revision or digest when the claim depends on a specific version. Ask for clarification if either identity is ambiguous.
2. Select explicit verification receipts for that exact pair. For supplied receipts, confirm the recorded task, artifact, and pass or fail outcome against the source. For supplied query results, scope the rows to the relevant case and preserve their source IDs.
3. Return one verdict and all matching evidence.

| Matching outcomes | Verdict |
| --- | --- |
| Pass | `verified` |
| Fail | `failed` |
| Pass and fail | `conflict` |
| No matching receipts | `unverified` |

Cite every matching source ID, including both sides of a conflict. Link to the original receipt where a source link is available. For `unverified`, return an empty evidence list and say if access to the receipts was unavailable.

## RDF workflow

Open the supplied verification graph with the available SPARQL tool. The included [ontology and SHACL shape](references/ontology.ttl) define the expected receipt structure. Use SHACL to check receipt fields, then confirm their values against the source. Run the [receipt query](references/evidence.rq) with `?case` bound to the IRI for the requested task and artifact. For an unbound query, retain only rows whose unique case ID maps to that exact pair. Keep the case ID attached to each returned source ID and outcome.

When receipts or scoped query results are already supplied, use them directly. The RDF workflow uses the caller's evidence graph.
