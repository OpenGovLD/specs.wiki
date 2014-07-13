The specification document will be very short and mostly consist of references to well-established external specifications and HTML-renderings of maschine readable files. To make this more understandable a separate Primer will be made available to demonstrate how everything works together.

Maschine readable components (with HTML rendering):
- Vocabulary specified using Hydra document
- Additional semantics specified using OWL

Verbal components:
- JSON-LD Profile (for "simple" JSON)
- Interoperability with OParl

# Conformance Criteria

## CLIENT:
MUST send `Accept` header with at least `application:ld+json`
MAY send `Accept-Language`

## SERVER:
MUST accept client requests for `application:ld+json`
MUST accept `Accept-Language`

