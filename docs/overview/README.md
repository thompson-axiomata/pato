# Phenotype and Trait Ontology (PATO) at a glance

![Phenotype and Trait Ontology (PATO) overview: Top level; Reused ontologies; Domain](overview.svg)

Drawn from PATO in this repository. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Top level | Continuants (1), Occurrents (1) |
| Reused ontologies | Gene Ontology (3,230), Uberon anatomy (1,669), Cell Ontology (439), ChEBI chemicals (379), NCBI Taxonomy (34) |
| Domain | Morphology (698), Organismal quality (166), Quality of a substance (171), Position (137), Process characteristic (142), Increased object quality (113), Decreased object quality (104), Normal object quality (82) |

## Relationships on the map

- Gene Ontology → `results in development of` → Uberon anatomy
- Gene Ontology → `results in acquisition of features of` → Cell Ontology
- Gene Ontology → `has primary input` → ChEBI chemicals
- Cell Ontology → `has characteristic` → Morphology
- Uberon anatomy → `has quality` → Morphology
- Uberon anatomy → `has quality` → Quality of a substance
- Morphology → `has part` → Decreased object quality

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
