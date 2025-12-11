
# BFO Entity (Schema)

`ogc.bbr.bfo.core.classes.Entity` *v2020*

An entity is anything that exists or has existed or will exist

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Entity

## Description

(Elucidation) An entity is anything that exists or has existed or will exist

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000001
- **Identifier**: 001-BFO
- **Label**: entity

## Examples

- Julius Caesar; the Second World War; your body mass index; Verdi's Requiem

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000001](http://purl.obolibrary.org/obo/BFO_0000001)

## Examples

### Simple Entity Example
#### json
```json
{
  "type": "Entity",
  "id": "http://example.org/entity/001",
  "label": "Example Entity"
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Entity/context.jsonld",
  "type": "Entity",
  "id": "http://example.org/entity/001",
  "label": "Example Entity"
}
```

#### ttl
```ttl
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/entity/001> a <file:///github/workspace/Entity> ;
    rdfs:label "Example Entity" .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO Entity - the root class of all BFO entities
type: object
properties:
  type:
    type: string
    const: Entity
    x-jsonld-id: '@type'
  id:
    type: string
    format: uri
    x-jsonld-id: '@id'
  label:
    type: string
    description: Human-readable label for the entity
    x-jsonld-id: http://www.w3.org/2000/01/rdf-schema#label
required:
- type
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_
  rdfs: http://www.w3.org/2000/01/rdf-schema#
  skos: http://www.w3.org/2004/02/skos/core#

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Entity/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Entity/schema.yaml)


# JSON-LD Context

```jsonld
{
  "@context": {
    "type": "@type",
    "id": "@id",
    "label": "rdfs:label",
    "bfo": "http://purl.obolibrary.org/obo/BFO_",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "skos": "http://www.w3.org/2004/02/skos/core#",
    "@version": 1.1
  }
}
```

You can find the full JSON-LD context here:
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Entity/context.jsonld)

## Sources

* [BFO 2020 - Entity](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/Entity`

