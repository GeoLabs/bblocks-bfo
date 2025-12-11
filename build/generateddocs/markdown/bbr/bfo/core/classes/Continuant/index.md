
# BFO Continuant (Schema)

`ogc.bbr.bfo.core.classes.Continuant` *v2020*

A continuant is an entity that persists, endures, or continues to exist through time while maintaining its identity

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Continuant

## Description

(Elucidation) A continuant is an entity that persists, endures, or continues to exist through time while maintaining its identity

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000002
- **Identifier**: 008-BFO
- **Label**: continuant
- **SubClass Of**: BFO_0000001

## Examples

- A human being; a tennis ball; a cave; a region of space; someone's temperature

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000002](http://purl.obolibrary.org/obo/BFO_0000002)

## Examples

### Continuant Example
#### json
```json
{
  "type": "Continuant",
  "id": "http://example.org/continuant/building-001",
  "label": "Example Building",
  "exists_at": "http://example.org/time/2025"
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Continuant/context.jsonld",
  "type": "Continuant",
  "id": "http://example.org/continuant/building-001",
  "label": "Example Building",
  "exists_at": "http://example.org/time/2025"
}
```

#### ttl
```ttl
@prefix ns1: <http://purl.obolibrary.org/obo/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/continuant/building-001> a <file:///github/workspace/Continuant> ;
    rdfs:label "Example Building" ;
    ns1:BFO_0000108 <http://example.org/time/2025> .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO Continuant - an entity that persists through time
type: object
properties:
  type:
    type: string
    const: Continuant
    x-jsonld-id: '@type'
  id:
    type: string
    format: uri
    x-jsonld-id: '@id'
  label:
    type: string
    x-jsonld-id: http://www.w3.org/2000/01/rdf-schema#label
  exists_at:
    type: string
    format: uri
    description: Temporal region at which the continuant exists
    x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000108
    x-jsonld-type: '@id'
required:
- type
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_
  rdfs: http://www.w3.org/2000/01/rdf-schema#

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Continuant/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Continuant/schema.yaml)


# JSON-LD Context

```jsonld
{
  "@context": {
    "type": "@type",
    "id": "@id",
    "label": "rdfs:label",
    "exists_at": {
      "@id": "bfo:0000108",
      "@type": "@id"
    },
    "bfo": "http://purl.obolibrary.org/obo/BFO_",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "@version": 1.1
  }
}
```

You can find the full JSON-LD context here:
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Continuant/context.jsonld)

## Sources

* [BFO 2020 - Continuant](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/Continuant`

