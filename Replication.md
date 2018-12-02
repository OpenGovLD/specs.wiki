## Criteria

* replicate only required data segments
* number of requests
* amount of processing on server
* no special solutions
* JSON serialisation should be possible

## Open Questions

* Can SPARQL be used ?
* (How) Can Triple Pattern Fragments (TPF) be used?

## Literature (not sorted or ordered)

* [Existing patch approaches](https://github.com/solid/node-solid-server/wiki/Existing-patch-approaches), compiled by Ruben Verborgh

### RDF Patch
* [RDF Patch](https://afs.github.io/rdf-delta/rdf-patch.html), relation to following spec version is to be clarified
* [RDF Patch – Describing Changes to an RDF Dataset](https://afs.github.io/rdf-patch/), Unofficial Draft 26 August 2014

### LD Patch
* [Why LD Patch](https://bertails.org/2014/09/20/why-ldpatch/), by Alexandre Bertails
* [Linked Data Patch Format](https://www.w3.org/TR/ldpatch/), W3C Working Group Note 28 July 2015

### SPARQL
* [RDF lists and SPARQL](http://www.snee.com/bobdc.blog/2014/04/rdf-lists-and-sparql.html), by Bob DuCharme
* [SPARQL 1.1 Graph Store HTTP Protocol](https://www.w3.org/TR/sparql11-http-rdf-update/#http-patch), W3C Recommendation 21 March 2013, in particular: 5.7 HTTP PATCH (Informative)
* [Updating RDF Lists with SPARQL](http://seaborne.blogspot.de/2011/03/updating-rdf-lists-with-sparql.html), by Andy Seaborne

### Others
* [Delta: an ontology for the distribution of
differences between RDF graphs](https://www.w3.org/DesignIssues/lncs04/Diff.pdf), Tim Berners-Lee and Dan Connolly
* [Delta - Synchronizing RDF Datasets](https://afs.github.io/rdf-delta/delta.html)
* [LDP PATCH Proposals](https://www.w3.org/2012/ldp/wiki/LDP_PATCH_Proposals) brief descriptions of eight proposals
* [Der OParl Update-Mechanismus: schnelles Aktualisieren eines lokalen Bestandes](https://oparl.org/2017/09/05/der-oparl-update-mechanismus-schnelles-aktualisieren-eines-lokalen-bestandes), by Ernesto Ruge
* [Replication and Versioning of Partial RDF Graphs](https://link.springer.com/content/pdf/10.1007%2F978-3-642-13486-9_3.pdf), by Bernhard Schandl
* [Context-driven RDF Data Replication on Mobile Devices](http://www.semantic-web-journal.net/sites/default/files/swj130_3.pdf), by Stefan Zander and Bernhard Schandl
* [Replication for Linked Data](http://laurensrietveld.nl/pdf/Replication_for_Linked_Data.pdf), by Laurens Rietveld
* [JavaScript Object Notation (JSON) Patch](https://tools.ietf.org/html/rfc6902), RFC 6902
* [PATCH Method for HTTP](https://tools.ietf.org/html/rfc5789), RFC 5789
* [Continuous Client-side Query Evaluation over Dynamic Linked Data](http://rubensworks.net/raw/publications/2016/Continuous_Client-Side_Query_Evaluation_over_Dynamic_Linked_Data.pdf), Ruben Taelman, Ruben Verborgh, Pieter Colpaert, Erik Mannens, and Rik Van de Walle