
# BFO Material Entity (Schema)

`ogc.bbr.bfo.core.classes.MaterialEntity` *v2020*

A material entity is an independent continuant that has some portion of matter as proper or improper continuant part

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Material Entity

## Description

(Elucidation) A material entity is an independent continuant that has some portion of matter as proper or improper continuant part.

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000040
- **Identifier**: 024-BFO
- **Label**: material entity
- **SubClass Of**: BFO_0000004

## Examples

- a human being
- the planet earth
- this aggregate of molecules
- a cell
- an organism

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000040](http://purl.obolibrary.org/obo/BFO_0000040)

## Examples

### Material Entity Example
#### json
```json
{
  "type": "MaterialEntity",
  "id": "http://example.org/organism/person-001",
  "label": "John Doe",
  "has_quality": [
    {
      "type": "Quality",
      "id": "http://example.org/quality/mass-001",
      "label": "mass of 75kg"
    }
  ],
  "has_role": [
    {
      "type": "Role",
      "id": "http://example.org/role/engineer-001",
      "label": "engineer role"
    }
  ]
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/MaterialEntity/context.jsonld",
  "type": "MaterialEntity",
  "id": "http://example.org/organism/person-001",
  "label": "John Doe",
  "has_quality": [
    {
      "type": "Quality",
      "id": "http://example.org/quality/mass-001",
      "label": "mass of 75kg"
    }
  ],
  "has_role": [
    {
      "type": "Role",
      "id": "http://example.org/role/engineer-001",
      "label": "engineer role"
    }
  ]
}
```

#### ttl
```ttl
@prefix ns1: <http://purl.obolibrary.org/obo/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/organism/person-001> a <file:///github/workspace/MaterialEntity> ;
    rdfs:label "John Doe" ;
    ns1:BFO_0000086 <http://example.org/quality/mass-001> ;
    ns1:BFO_0000087 <http://example.org/role/engineer-001> .

<http://example.org/quality/mass-001> a <file:///github/workspace/Quality> ;
    rdfs:label "mass of 75kg" .

<http://example.org/role/engineer-001> a <file:///github/workspace/Role> ;
    rdfs:label "engineer role" .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO Material Entity - an independent continuant with material parts
type: object
properties:
  type:
    type: string
    const: MaterialEntity
    x-jsonld-id: '@type'
  id:
    type: string
    format: uri
    x-jsonld-id: '@id'
  label:
    type: string
    x-jsonld-id: http://www.w3.org/2000/01/rdf-schema#label
  has_quality:
    oneOf:
    - type: object
    - type: array
      items:
        type: object
    description: Quality inhering in this material entity
    x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000086
    x-jsonld-type: '@id'
  has_role:
    oneOf:
    - type: object
    - type: array
      items:
        type: object
    description: Role inhering in this material entity
    x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000087
    x-jsonld-type: '@id'
  participates_in:
    oneOf:
    - type: object
    - type: array
      items:
        type: object
    description: Process in which this material entity participates
    x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000056
    x-jsonld-type: '@id'
  located_in:
    type: string
    format: uri
    description: Spatial region where this material entity is located
    x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000171
    x-jsonld-type: '@id'
required:
- type
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_
  rdfs: http://www.w3.org/2000/01/rdf-schema#

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/MaterialEntity/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/MaterialEntity/schema.yaml)


# JSON-LD Context

```jsonld
{
  "@context": {
    "type": "@type",
    "id": "@id",
    "label": "rdfs:label",
    "has_quality": {
      "@id": "bfo:0000086",
      "@type": "@id"
    },
    "has_role": {
      "@id": "bfo:0000087",
      "@type": "@id"
    },
    "participates_in": {
      "@id": "bfo:0000056",
      "@type": "@id"
    },
    "located_in": {
      "@id": "bfo:0000171",
      "@type": "@id"
    },
    "bfo": "http://purl.obolibrary.org/obo/BFO_",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "@version": 1.1
  }
}
```

You can find the full JSON-LD context here:
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/MaterialEntity/context.jsonld)

## Sources

* [BFO 2020 - Material Entity](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/MaterialEntity`

