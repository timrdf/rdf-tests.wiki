### Getting Oriented

[sparql11/index.html](https://github.com/timrdf/rdf-tests/blob/gh-pages/sparql11/index.html) is a work in progress of a disbanded WG.

*Tests are divided into collections (corresponding to directories) for manageability.  Each collection of tests has a manifest file within its directory (usually named manifest.ttl, but sometimes manifest.n3). There is also a number of overall manifests containing entries pointing to the individual test collection manifests:*

```
bash-3.2$ find . -name manifest.ttl -o -name manifest.nt
./data-r2/algebra/manifest.ttl
./data-r2/ask/manifest.ttl
./data-r2/basic/manifest.ttl
./data-r2/bnode-coreference/manifest.ttl
./data-r2/boolean-effective-value/manifest.ttl
./data-r2/bound/manifest.ttl
./data-r2/cast/manifest.ttl
./data-r2/construct/manifest.ttl
./data-r2/dataset/manifest.ttl
./data-r2/distinct/manifest.ttl
./data-r2/expr-builtin/manifest.ttl
./data-r2/expr-equals/manifest.ttl
./data-r2/expr-ops/manifest.ttl
./data-r2/graph/manifest.ttl
./data-r2/i18n/manifest.ttl
./data-r2/open-world/manifest.ttl
./data-r2/optional/manifest.ttl
./data-r2/optional-filter/manifest.ttl
./data-r2/reduced/manifest.ttl
./data-r2/regex/manifest.ttl
./data-r2/solution-seq/manifest.ttl
./data-r2/sort/manifest.ttl
./data-r2/syntax-sparql1/manifest.ttl
./data-r2/syntax-sparql2/manifest.ttl
./data-r2/syntax-sparql3/manifest.ttl
./data-r2/syntax-sparql4/manifest.ttl
./data-r2/syntax-sparql5/manifest.ttl
./data-r2/triple-match/manifest.ttl
./data-r2/type-promotion/manifest.ttl
./data-sparql11/add/manifest.ttl
./data-sparql11/aggregates/manifest.ttl
./data-sparql11/basic-update/manifest.ttl
./data-sparql11/bind/manifest.ttl
./data-sparql11/bindings/manifest.ttl
./data-sparql11/clear/manifest.ttl
./data-sparql11/construct/manifest.ttl
./data-sparql11/copy/manifest.ttl
./data-sparql11/csv-tsv-res/manifest.ttl
./data-sparql11/delete/manifest.ttl
./data-sparql11/delete-data/manifest.ttl
./data-sparql11/delete-insert/manifest.ttl
./data-sparql11/delete-where/manifest.ttl
./data-sparql11/drop/manifest.ttl
./data-sparql11/entailment/manifest.ttl
./data-sparql11/exists/manifest.ttl
./data-sparql11/functions/manifest.ttl
./data-sparql11/grouping/manifest.ttl
./data-sparql11/json-res/manifest.ttl
./data-sparql11/move/manifest.ttl
./data-sparql11/negation/manifest.ttl
./data-sparql11/project-expression/manifest.ttl
./data-sparql11/property-path/manifest.ttl
./data-sparql11/protocol/manifest.ttl
./data-sparql11/service/manifest.ttl
./data-sparql11/service-description/manifest.ttl
./data-sparql11/subquery/manifest.ttl
./data-sparql11/syntax-fed/manifest.ttl
./data-sparql11/syntax-query/manifest.ttl
./data-sparql11/syntax-update-1/manifest.ttl
./data-sparql11/syntax-update-2/manifest.ttl
./data-sparql11/update-silent/manifest.ttl
```