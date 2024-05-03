# An information-preserving, schema-less encoding of RDF in Property Graphs.

Several methods have been suggested to map RDF graphs to Property Graphs (Matsumoto et al 2018, Angleset al. 2020 ...).

## RDF model

RDF consists of: resources, triples, blank nodes, values with optional data type and language tags. In particular the latter (language tags) are often forgotten in academic context although practically relevant, e.g. in SKOS.

~~~ttl
<A> <B> <C> . # Triple
_:D <E> "F"^^<G>, "H"@i . # blank as subject/object, data type, language tag
~~~

## PG data model

See [PG format specification](https://pg-format.github.io/specification/). In contrast to Angleset et al (2020), labels are optional and nodes can have multiple labels.

## References
- Shota Matsumoto, Ryota Yamanaka, Hirokazu Chiba (2018): Mapping RDF Graphs to Property Graphs. https://arxiv.org/abs/1812.01801
- R. Angleset al. (2020): Mapping RDF Databases to Property Graph Databases. https://doi.org/10.1109/ACCESS.2020.2993117