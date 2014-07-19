_This page will be converted to English incrementally_
---

Create and host [skos:Concept](http://www.w3.org/TR/2009/REC-skos-reference-20090818/#concepts) Objects.

## Body

Body:classification - Art der Körperschaft

## Organization)

In der Praxis sind zwei Arten von Gruppierungen besonders wichtig, weshalb es hilfreich sein könnte, diese mittels skos:Concept identifizieren zu können:

* **Fraktionen**: politische Gruppierungen, die in Parlamenten und Gremien häufig gemeinsam abstimmen.
* **Ausschüsse**: Fachgremien, die beispielsweise Vorlagen beraten und dem Parlament eine Beschlussempfehlung geben

Gleichzeitig ist es durchaus denkbar, dass für diese beiden grundlegenden Arten von Gruppierungen in Zukunft separate Klassen definiert werden - die dann Unterklassen von "Organization" würden.

## Paper

Hier scheinen auf den ersten Blick große Ähnlichkeiten zwischen den Parlamenten zu bestehen. Auf den zweiten Blick entpuppen sich die Bezeichnungen als häufig im Detail unterschiedlich.

Bezeichnet beispielsweise die Stadt Köln einen Antrag als "Antrag nach § 3 der Geschäftsordnung", dann ist damit die Geschäftsordnung des Rates der Stadt Köln gemeint. Ob diese Art von Antrag in allen Details identisch mit einem anderen Antrag aus der Geschäftsordnung eines anderen Stadtrates ist, wäre nur nach aufwändiger Prüfung zu ermitteln.

Denkbar ist, dass OpenGovLD für die Klassifizierung von Drucksachen nur grobe Kategorien bereitstellt, die dann durch genauere Definitionen vom jeweiligen Betreiber ergänzt werden können. Beispiele:

* **Anfrage**: z. B. Frage einer Fraktion ode mehrerer Fraktionen an die Stadtverwaltung
* **Antrag**
* **Beschlussvorlage**
* **Mitteilung**: z. B. Informationen der Stadtverwaltung an den Rat oder einen Ausschuss
* ...

## Membership

## JSON-LD Example

**Arten von Drucksachen** (Paper)

```json
{
    "@context": {
        ...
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
            "skos:altLabel": {
                "@language": "de",
                "@value": "Vorlage"
            },
            "skos:definition": "Eine nicht näher definierte Drucksache"
        },
        {
            "@id": "opengov:papertypes#request",
            "@type": "skos:Concept",
            "skos:prefLabel": {
                "@language": "de",
                "@value": "Antrag"
            },
            "skos:definition": "Eine Drucksache, die von einer Fraktion oder einer Gruppe von Abgeordneten erstellt wurde. Mit dem Antrag wird das Parlament aufgefordert, etwas Bestimmtes zu beschließen."
        },
        {
            "@id": "opengov:papertypes#question",
            "@type": "skos:Concept",
            "skos:prefLabel": {
                "@language": "de",
                "@value": "Anfrage"
            },
            "skos:definition": "Eine Drucksache, die von einer Fraktion oder einer Gruppe von Abgeordneten erstellt wurde. Sie enthält eine oder mehrere Fragen an die Regierung oder Verwaltung."
        },
        {
            "@id": "opengov:papertypes#response",
            "@type": "skos:Concept",
            "skos:prefLabel": {
                "@language": "de",
                "@value": "Antwort"
            },
            "skos:definition": "Eine Drucksache, mit der eine Anfrage beantwortet wird."
        },
        {
            "@id": "opengov:papertypes#bulletin",
            "@type": "skos:Concept",
            "skos:prefLabel": {
                "@language": "de",
                "@value": "Mitteilung"
            },
            "skos:definition": "Eine Drucksache, die von der Regierung oder Verwaltung erstellt wurde. Sie enthält Informationen an das Parlament oder an Gremien des Parlaments."
        },
        {
            "@id": "opengov:papertypes#draftresolution",
            "@type": "skos:Concept",
            "skos:prefLabel": {
                "@language": "de",
                "@value": "Beschlussvorlage"
            },
            "skos:definition": "Eine Drucksache, die einen Entwurf eines Beschlusses enthält, der vom Parlament oder einem parlamentarischen Gremium gefasst werden soll."
        }
    ]
}
```

TODO: Das obige Beispiel kann vereinfacht werden durch Angabe der Standardsprache Deutsch im Kontext. Dann entfällt die Notwendigkeit von "@language" und "@value" und es reicht so etwas:
```
            "skos:prefLabel": "Beschlussvorlage",
```

TODO: Zudem sollte auch "skos:definition" ein Sprach-Tag erhalten, was ebenfalls über den Kontext funktioniert.

TODO: Das bisherige Beispiel (Kontext, aber nur rudimentär) illustriert auch eine Problematik bezüglich der Anforderungen an Clients. Diese müssen auch teilweise oder vollständig expandierte JSON-LD Dokumente verarbeiten können (Profile für diese Dokumente?!). 

TODO: Die hierarchische Beziehung zwischen den Arten von Drucksachen sollte mittels weiterer SKOS-Eigenschaften abgebildet werden.