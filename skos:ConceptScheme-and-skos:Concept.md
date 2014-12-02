_This page will be converted to English incrementally_

---

Create and host [skos:Concept](http://www.w3.org/TR/2009/REC-skos-reference-20090818/#concepts) Objects.

## Body

Body:classification - Art der Körperschaft

## Organization

Three kinds of organizations are relevant:

* **Fraktionen** (political caucus): politische Gruppierungen, die in Parlamenten und Gremien häufig gemeinsam abstimmen.
* **Ausschüsse** (committee): Fachgremien, die beispielsweise Vorlagen beraten und dem Parlament eine Beschlussempfehlung geben
* **political grouping**: external to the body, can be a party but also a loose group

These could be modeled either using skos or by creating subclasses of "Organization".

## Paper

There are similarities between different kinds of parliaments. But details are different.

Bezeichnet beispielsweise die Stadt Köln einen Antrag als "Antrag nach § 3 der Geschäftsordnung", dann ist damit die Geschäftsordnung des Rates der Stadt Köln gemeint. Ob diese Art von Antrag in allen Details identisch mit einem anderen Antrag aus der Geschäftsordnung eines anderen Stadtrates ist, wäre nur nach aufwändiger Prüfung zu ermitteln.

Denkbar ist, dass OpenGovLD für die Klassifizierung von Drucksachen nur grobe Kategorien bereitstellt, die dann durch genauere Definitionen vom jeweiligen Betreiber ergänzt werden können. Beispiele:

* **Anfrage**: z. B. Frage einer Fraktion oder mehrerer Fraktionen an die Stadtverwaltung
* **Antrag**
* **Beschlussvorlage**
* **Mitteilung**: z. B. Informationen der Stadtverwaltung an den Rat oder einen Ausschuss
* ...

## Membership

## JSON-LD Example

**Arten von Drucksachen** (Paper)
(this example exists only to illustrate the use of skos, it is not a suggestion for paper and other terms.)

```json
{
    "@context": {
        "opengov": "http://www.w3.org/ns/opengov#",
        "skos": "http://www.w3.org/2004/02/skos/core#"
    },
    "@id": "opengov:papertypes",
    "@graph": [
        {
            "@id": "opengov:papertypes#paper",
            "@type": "skos:Concept",
            "skos:prefLabel": {
                "@language": "de",
                "@value": "Drucksache"
            },
            "skos:prefLabel": {
                "@language": "en",
                "@value": "Document"
            },
            "skos:altLabel": {
                "@language": "de",
                "@value": "Vorlage"
            },
            "skos:definition": {
                "@language": "de",
                "@value": "Eine nicht näher definierte Drucksache"
            },
            "skos:definition": {
                "@language": "en",
                "@value": "generic document"
            }
        },
        {
            "@id": "opengov:papertypes#request",
            "@type": "skos:Concept",
            "skos:prefLabel": {
                "@language": "de",
                "@value": "Antrag"
            },
            "skos:prefLabel": {
                "@language": "en",
                "@value": "motion"
            },
            "skos:definition": {
                "@language": "de",
                "@value": "Eine Drucksache, die von einer Fraktion oder einer Gruppe von Abgeordneten erstellt wurde. Mit dem Antrag wird das Parlament aufgefordert, etwas Bestimmtes zu beschließen."
            },
            "skos:definition": {
                "@language": "en",
                "@value": "this string should be an English translation of the definition of the German term 'Antrag'."
            }
        },
        {
            "@id": "opengov:papertypes#question",
            "@type": "skos:Concept",
            "skos:prefLabel": {
                "@language": "de",
                "@value": "Anfrage"
            },
            "skos:definition": {
                "@language": "de",
                "@value": "Eine Drucksache, die von einer Fraktion oder einer Gruppe von Abgeordneten erstellt wurde. Sie enthält eine oder mehrere Fragen an die Regierung oder Verwaltung."
            }
        },
        {
            "@id": "opengov:papertypes#response",
            "@type": "skos:Concept",
            "skos:prefLabel": {
                "@language": "de",
                "@value": "Antwort"
            },
            "skos:definition": {
                "@language": "de",
                "@value": "Eine Drucksache, mit der eine Anfrage beantwortet wird."
            }
        },
        {
            "@id": "opengov:papertypes#bulletin",
            "@type": "skos:Concept",
            "skos:prefLabel": {
                "@language": "de",
                "@value": "Mitteilung"
            },
            "skos:definition": {
                "@language": "de",
                "@value": "Eine Drucksache, die von der Regierung oder Verwaltung erstellt wurde. Sie enthält Informationen an das Parlament oder an Gremien des Parlaments."
            }
        },
        {
            "@id": "opengov:papertypes#draftresolution",
            "@type": "skos:Concept",
            "skos:prefLabel": {
                "@language": "de",
                "@value": "Beschlussvorlage"
            },
            "skos:definition": {
                "@language": "de",
                "@value": "Eine Drucksache, die einen Entwurf eines Beschlusses enthält, der vom Parlament oder einem parlamentarischen Gremium gefasst werden soll."
            }
        }
    ]
}
```

TODO: Using JSON-LD language maps might simplify the example.

TODO: The examle above might be simplified by specifying a default language in the context. Then something like this would automatically result in the correct language tagging:
```
            "skos:prefLabel": "Beschlussvorlage",
```

TODO: Das bisherige Beispiel (Kontext, aber nur rudimentär) illustriert auch eine Problematik bezüglich der Anforderungen an Clients. Diese müssen auch teilweise oder vollständig expandierte JSON-LD Dokumente verarbeiten können (Profile für diese Dokumente?!). 

TODO: Die hierarchische Beziehung zwischen den Arten von Drucksachen sollte mittels weiterer SKOS-Eigenschaften abgebildet werden.