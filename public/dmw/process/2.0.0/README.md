# DMW process ontology 2.0.0: what you need to use it outside DMW

The ontology: `../2.0.0.ttl`. The rules DMW checks a process graph by: `process-shapes.ttl`.

Example graphs:

- `examples/a-run-s-provenance-as-dmw-records-it.ttl`
- `examples/a-workflow-as-dmw-writes-it.ttl`

Questions you can ask of a process graph, one SPARQL query each; a comment above
the query says whether DMW checks its answer:

- `queries/pcq-1-which-process-schemas-are-affected-if-a-tool-changes.rq`
- `queries/pcq-10-which-items-are-a-more-specific-kind-of-another-item.rq`
- `queries/pcq-2-which-steps-can-change-the-ontology.rq`
- `queries/pcq-3-which-process-items-have-no-curator.rq`
- `queries/pcq-4-which-active-items-pin-a-deprecated-item-and-what-repl.rq`
- `queries/pcq-5-which-roles-do-the-project-s-own-process-schemas-and-t.rq`
- `queries/pcq-6-which-process-schemas-read-an-artifact-directly-or-thr.rq`
- `queries/pcq-7-which-tools-call-a-model-and-which-steps-reach-them.rq`
- `queries/pcq-9-which-results-came-from-a-withdrawn-item-for-re-review.rq`

## Imports

- <http://purl.org/net/p-plan#>: not in this release; read from its IRI
- <http://www.w3.org/2004/02/skos/core>: not in this release; read from its IRI
- <http://www.w3.org/ns/prov-o#>: not in this release; read from its IRI
- <https://w3id.org/hisqu/dmw/process/core/2.0.0>: this release's `../core/2.0.0.ttl` (the catalogue maps it)

`catalog-v001.xml` maps this release's own IRIs to its files, so an
editor such as Protégé reads them offline.

## Check a process graph

DMW checks a process graph on its OWL 2 RL closure with the ontology. With pySHACL:

```sh
pip install pyshacl
pyshacl --shacl process-shapes.ttl --ont-graph ../2.0.0.ttl --inference owlrl examples/a-run-s-provenance-as-dmw-records-it.ttl
```

Each query reads the same closure: load the graph and the ontology, apply OWL 2 RL
(for example with the owlrl package), then run the query.
