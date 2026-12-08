---
title: Simple Knowledge Organiztaion System
---

## Simple Knowledge Organiztaion System
SKOS is a graph representaion of word/concept to crete thesaurus or dictionary.

It can express nodes and edges where 

- nodes are 
    - ConceptSchema
    - Concept
- edges are
    - Mapping
    - SemanticRelation
- nodes and edges can have labels
    - Lexical Labels
    - notaiotn label






```
@prefix ex:   <https://example.org/animals/> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .

ex:animalScheme a skos:ConceptScheme ;
    skos:prefLabel "Animal taxonomy"@en .

ex:animal a skos:Concept ;
    skos:prefLabel "Animal"@en ;
    skos:inScheme ex:animalScheme ;
    skos:hasTopConcept ex:animal .

ex:dog a skos:Concept ;
    skos:prefLabel "Dog"@en ;
    skos:inScheme ex:animalScheme ;
    skos:broader ex:animal .

ex:cat a skos:Concept ;
    skos:prefLabel "Cat"@en ;
    skos:inScheme ex:animalScheme ;
    skos:broader ex:animal .

ex:pig a skos:Concept ;
    skos:prefLabel "Pig"@en ;
    skos:inScheme ex:animalScheme ;
    skos:broader ex:animal .
```


## Reference
- https://www.w3.org/TR/skos-reference/
