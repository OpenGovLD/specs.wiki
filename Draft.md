Do *not* use this, work in progress :-)

oparl:LegislativeTerm

Description of legislative term.
Beschreibung einer Wahlperiode.

a context:

{
    "name": {
        "@id": "oparl:name",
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
    "@id": "beispielris:term/21",
    "@type": "oparl:LegislativeTerm",
    "name": "21. Wahlperiode",
    "startDate": "2010-12-03T16:30:00+01:00",
    "endDate":  "2013-12-03T16:30:00+01:00"
},

{
    "name": "Nutzerfreundliche Bezeichnung der Wahlperiode."@de,
    "name": "Userfriendly name of legislative term."@en,
    "type": xsd:string,
    "cardinality": 1,
    "requirement": ZWINGEND
},

{
    "startDate": "Der erste Tag der Wahlperiode."@de,
    "startDate": "The first day of the legislative term."@en,
    "type": xsd:date,
    "cardinality": 0 bis 1,
    "requirement": EMPFOHLEN
},

{
    "endDate": "Der letzte Tag der Wahlperiode."@de,
    "endDate": "The last day of the legislative term"@en,
    "type": xsd:date,
    "cardinality": 0 bis 1,
    "requirement": EMPFOHLEN
}