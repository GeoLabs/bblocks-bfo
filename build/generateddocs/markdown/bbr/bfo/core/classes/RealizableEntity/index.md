
# BFO Realizable Entity (Schema)

`ogc.bbr.bfo.core.classes.RealizableEntity` *v2020*

A specifically dependent continuant that can be realized in or during a process

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Realizable Entity

## Description

(Elucidation) A realizable entity is a specifically dependent continuant that inheres in some independent continuant which is not a spatial region & which is of a type some instances of which are realized in processes of a correlated type

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000017
- **Identifier**: 058-BFO
- **Label**: realizable entity
- **SubClass Of**: BFO_0000020

## Examples

- The role of being a doctor
- the role of this boundary to delineate where Utah and Colorado meet
- the function of your reproductive organs
- the disposition of your blood to coagulate
- the disposition of this piece of metal to conduct electricity

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000017](http://purl.obolibrary.org/obo/BFO_0000017)

## Examples

### RealizableEntity Example
#### json
```json
{
  "type": "RealizableEntity",
  "id": "http://example.org/realizableentity/001",
  "label": "Example RealizableEntity"
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/RealizableEntity/context.jsonld",
  "type": "RealizableEntity",
  "id": "http://example.org/realizableentity/001",
  "label": "Example RealizableEntity"
}
```

#### ttl
```ttl
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/realizableentity/001> a <file:///github/workspace/RealizableEntity> ;
    rdfs:label "Example RealizableEntity" .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO RealizableEntity - realizable entity
type: object
properties:
  type:
    type: string
    const: RealizableEntity
    x-jsonld-id: '@type'
  id:
    type: string
    format: uri
    x-jsonld-id: '@id'
  label:
    type: string
    x-jsonld-id: http://www.w3.org/2000/01/rdf-schema#label
required:
- type
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_
  rdfs: http://www.w3.org/2000/01/rdf-schema#

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/RealizableEntity/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/RealizableEntity/schema.yaml)


# JSON-LD Context

```jsonld
{
  "@context": {
    "type": "@type",
    "id": "@id",
    "label": "rdfs:label",
    "bfo": "http://purl.obolibrary.org/obo/BFO_",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "@version": 1.1
  }
}
```

You can find the full JSON-LD context here:
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/RealizableEntity/context.jsonld)

## Sources

* [BFO 2020 - RealizableEntity](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/RealizableEntity`

