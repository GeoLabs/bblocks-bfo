
# BFO Process (Schema)

`ogc.bbr.bfo.core.classes.Process` *v2020*

A process is an occurrent that has temporal proper parts and depends on some material entity

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Process

## Description

A process is an occurrent that has temporal proper parts and for some time t, p s-depends_on some material entity at t.

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000015
- **Identifier**: 015-BFO
- **Label**: process
- **SubClass Of**: BFO_0000003

## Examples

- a process of cell division
- a beating of the heart

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000015](http://purl.obolibrary.org/obo/BFO_0000015)

## Examples

### Process Example
#### json
```json
{
  "type": "Process",
  "id": "http://example.org/process/manufacturing-001",
  "label": "Manufacturing Process",
  "has_participant": [
    {
      "type": "MaterialEntity",
      "id": "http://example.org/machine/cnc-001",
      "label": "CNC Machine"
    }
  ],
  "occurs_in": "http://example.org/site/factory-001"
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Process/context.jsonld",
  "type": "Process",
  "id": "http://example.org/process/manufacturing-001",
  "label": "Manufacturing Process",
  "has_participant": [
    {
      "type": "MaterialEntity",
      "id": "http://example.org/machine/cnc-001",
      "label": "CNC Machine"
    }
  ],
  "occurs_in": "http://example.org/site/factory-001"
}
```

#### ttl
```ttl
@prefix ns1: <http://purl.obolibrary.org/obo/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/process/manufacturing-001> a <file:///github/workspace/Process> ;
    rdfs:label "Manufacturing Process" ;
    ns1:BFO_0000057 <http://example.org/machine/cnc-001> ;
    ns1:BFO_0000066 <http://example.org/site/factory-001> .

<http://example.org/machine/cnc-001> a <file:///github/workspace/MaterialEntity> ;
    rdfs:label "CNC Machine" .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO Process - an occurrent that unfolds through time
type: object
properties:
  type:
    type: string
    const: Process
    x-jsonld-id: '@type'
  id:
    type: string
    format: uri
    x-jsonld-id: '@id'
  label:
    type: string
    x-jsonld-id: http://www.w3.org/2000/01/rdf-schema#label
  has_participant:
    oneOf:
    - type: object
    - type: array
      items:
        type: object
    description: Continuant participating in this process
    x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000057
    x-jsonld-type: '@id'
  realizes:
    oneOf:
    - type: object
    - type: array
      items:
        type: object
    description: Realizable entity realized in this process
    x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000055
    x-jsonld-type: '@id'
  occurs_in:
    type: string
    format: uri
    description: Material or immaterial entity in which this process occurs
    x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000066
    x-jsonld-type: '@id'
required:
- type
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_
  rdfs: http://www.w3.org/2000/01/rdf-schema#

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Process/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Process/schema.yaml)


# JSON-LD Context

```jsonld
{
  "@context": {
    "type": "@type",
    "id": "@id",
    "label": "rdfs:label",
    "has_participant": {
      "@id": "bfo:0000057",
      "@type": "@id"
    },
    "realizes": {
      "@id": "bfo:0000055",
      "@type": "@id"
    },
    "occurs_in": {
      "@id": "bfo:0000066",
      "@type": "@id"
    },
    "bfo": "http://purl.obolibrary.org/obo/BFO_",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "@version": 1.1
  }
}
```

You can find the full JSON-LD context here:
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Process/context.jsonld)

## Sources

* [BFO 2020 - Process](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/Process`

