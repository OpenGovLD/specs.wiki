Do *not* use this, work in progress :-)

http://www.hydra-cg.com/spec/latest/core/

opengov:LegislativeTerm

"Description of legislative term."
"Beschreibung einer Wahlperiode."

a context:

{
    "name": {
        "@id": "opengov:name",
        "@type": "xsd:string"
    },
    "startDate": {
        "@id": "schorg:startDate",
        "@type": "xsd:dateTime"
    },
    "endDate": {
        "@id": "schorg:endDate",
        "@type": "xsd:dateTime"
    }   
}

{
    "@context": {
        "TODO": "use `schema:validFrom` and `schema:validThrough`"
    },
    "@id": "example-ris:term/21",
    "@type": "opengov:LegislativeTerm",
    "name": "21. Wahlperiode",
    "startDate": "2010-12-03T16:30:00+01:00",
    "endDate":  "2013-12-03T16:30:00+01:00"
},


{
  "@context": "http://www.w3.org/ns/hydra/context.jsonld",
  "@id": "http://api.example.com/doc/",
  "@type": "ApiDocumentation",
  "title": "OpenGovLD API",
  "description": "The OpenGovLD API can represent parliamentary data and is developed by the W3C Open Government Community Group",
  "entrypoint": "URL of the API's main entry point",
  "supportedClass": [
    ... Classes known to be supported by the Web API ...
    opengov:Body,
    opengov:LegislativeTerm,
    opengov:Person
  ],
  "possibleStatus": [
    ... Statuses that should be expected and handled properly ... 
  ]

{
    "label": "name".
    "comment": "Nutzerfreundliche Bezeichnung der Wahlperiode."@de,
    "comment": "Userfriendly name of legislative term."@en,
    "domain": "opengov:LegislativeTerm",
    "range": "xsd:string",
    "cardinality": 1,
    "requirement": ZWINGEND
},

{
    "label": "startDate",
    "comment": "Der erste Tag der Wahlperiode."@de,
    "comment": "The first day of the legislative term."@en,
    "domain": "opengov:LegislativeTerm",
    "range": "xsd:date",
    "cardinality": 0 bis 1,
    "requirement": EMPFOHLEN
},

{
    "label": "endDate",
    "comment": "Der letzte Tag der Wahlperiode."@de,
    "comment": "The last day of the legislative term"@en,
    "domain": "opengov:LegislativeTerm",
    "range": "xsd:date",
    "cardinality": 0 bis 1,
    "requirement": EMPFOHLEN
}

}