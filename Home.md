### Getting Oriented

[sparql11/index.html](https://github.com/timrdf/rdf-tests/blob/gh-pages/sparql11/index.html) is a work in progress of a disbanded WG.

*Tests are divided into collections (corresponding to directories) for manageability.  Each collection of tests has a manifest file within its directory (usually named manifest.ttl, but sometimes manifest.n3). There is also a number of overall manifests containing entries pointing to the individual test collection manifests:*

```
bash-3.2$ find . -name manifest.ttl -o -name manifest.nt
./nquads/manifest.ttl
./ntriples/manifest.ttl
./rdf-mt/manifest.ttl
./rdf-xml/manifest.ttl
./sparql11/data-r2/algebra/manifest.ttl
./sparql11/data-r2/ask/manifest.ttl
./sparql11/data-r2/basic/manifest.ttl
./sparql11/data-r2/bnode-coreference/manifest.ttl
./sparql11/data-r2/boolean-effective-value/manifest.ttl
./sparql11/data-r2/bound/manifest.ttl
./sparql11/data-r2/cast/manifest.ttl
./sparql11/data-r2/construct/manifest.ttl
./sparql11/data-r2/dataset/manifest.ttl
./sparql11/data-r2/distinct/manifest.ttl
./sparql11/data-r2/expr-builtin/manifest.ttl
./sparql11/data-r2/expr-equals/manifest.ttl
./sparql11/data-r2/expr-ops/manifest.ttl
./sparql11/data-r2/graph/manifest.ttl
./sparql11/data-r2/i18n/manifest.ttl
./sparql11/data-r2/open-world/manifest.ttl
./sparql11/data-r2/optional/manifest.ttl
./sparql11/data-r2/optional-filter/manifest.ttl
./sparql11/data-r2/reduced/manifest.ttl
./sparql11/data-r2/regex/manifest.ttl
./sparql11/data-r2/solution-seq/manifest.ttl
./sparql11/data-r2/sort/manifest.ttl
./sparql11/data-r2/syntax-sparql1/manifest.ttl
./sparql11/data-r2/syntax-sparql2/manifest.ttl
./sparql11/data-r2/syntax-sparql3/manifest.ttl
./sparql11/data-r2/syntax-sparql4/manifest.ttl
./sparql11/data-r2/syntax-sparql5/manifest.ttl
./sparql11/data-r2/triple-match/manifest.ttl
./sparql11/data-r2/type-promotion/manifest.ttl
./sparql11/data-sparql11/add/manifest.ttl
./sparql11/data-sparql11/aggregates/manifest.ttl
./sparql11/data-sparql11/basic-update/manifest.ttl
./sparql11/data-sparql11/bind/manifest.ttl
./sparql11/data-sparql11/bindings/manifest.ttl
./sparql11/data-sparql11/clear/manifest.ttl
./sparql11/data-sparql11/construct/manifest.ttl
./sparql11/data-sparql11/copy/manifest.ttl
./sparql11/data-sparql11/csv-tsv-res/manifest.ttl
./sparql11/data-sparql11/delete/manifest.ttl
./sparql11/data-sparql11/delete-data/manifest.ttl
./sparql11/data-sparql11/delete-insert/manifest.ttl
./sparql11/data-sparql11/delete-where/manifest.ttl
./sparql11/data-sparql11/drop/manifest.ttl
./sparql11/data-sparql11/entailment/manifest.ttl
./sparql11/data-sparql11/exists/manifest.ttl
./sparql11/data-sparql11/functions/manifest.ttl
./sparql11/data-sparql11/grouping/manifest.ttl
./sparql11/data-sparql11/json-res/manifest.ttl
./sparql11/data-sparql11/move/manifest.ttl
./sparql11/data-sparql11/negation/manifest.ttl
./sparql11/data-sparql11/project-expression/manifest.ttl
./sparql11/data-sparql11/property-path/manifest.ttl
./sparql11/data-sparql11/protocol/manifest.ttl
./sparql11/data-sparql11/service/manifest.ttl
./sparql11/data-sparql11/service-description/manifest.ttl
./sparql11/data-sparql11/subquery/manifest.ttl
./sparql11/data-sparql11/syntax-fed/manifest.ttl
./sparql11/data-sparql11/syntax-query/manifest.ttl
./sparql11/data-sparql11/syntax-update-1/manifest.ttl
./sparql11/data-sparql11/syntax-update-2/manifest.ttl
./sparql11/data-sparql11/update-silent/manifest.ttl
./trig/manifest.ttl
./turtle/manifest.ttl
```