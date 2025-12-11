
# BFO Role (Schema)

`ogc.bbr.bfo.core.classes.Role` *v2020*

A role is a realizable entity that exists because its bearer is in some special physical, social, or institutional set of circumstances

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Role

## Description

(Elucidation) A role b is a realizable entity such that b exists because there is some single bearer that is in some special physical, social, or institutional set of circumstances in which this bearer does not have to be & b is not such that, if it ceases to exist, then the physical make-up of the bearer is thereby changed

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000023
- **Identifier**: 061-BFO
- **Label**: role
- **SubClass Of**: BFO_0000017

## Examples

- The priest role
- the student role
- the role of subject in a clinical trial
- the role of a stone in marking a property boundary
- the role of a boundary to demarcate two neighbouring administrative territories
- the role of a building in serving as a military target

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000023](http://purl.obolibrary.org/obo/BFO_0000023)

## Examples

### Role Example
#### json
```json
{
  "type": "Role",
  "id": "http://example.org/role/patient-001",
  "label": "patient role",
  "role_of": "http://example.org/person/john-doe",
  "realized_in": "http://example.org/process/medical-consultation-001"
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Role/context.jsonld",
  "type": "Role",
  "id": "http://example.org/role/patient-001",
  "label": "patient role",
  "role_of": "http://example.org/person/john-doe",
  "realized_in": "http://example.org/process/medical-consultation-001"
}
```

#### ttl
```ttl
@prefix ns1: <http://purl.obolibrary.org/obo/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/role/patient-001> a <file:///github/workspace/Role> ;
    rdfs:label "patient role" ;
    ns1:BFO_0000054 <http://example.org/process/medical-consultation-001> ;
    ns1:BFO_0000081 <http://example.org/person/john-doe> .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO Role - a realizable entity realized in processes
type: object
properties:
  type:
    type: string
    const: Role
    x-jsonld-id: '@type'
  id:
    type: string
    format: uri
    x-jsonld-id: '@id'
  label:
    type: string
    x-jsonld-id: http://www.w3.org/2000/01/rdf-schema#label
  role_of:
    type: string
    format: uri
    description: Entity that bears this role
    x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000081
    x-jsonld-type: '@id'
  realized_in:
    type: string
    format: uri
    description: Process in which this role is realized
    x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000054
    x-jsonld-type: '@id'
required:
- type
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_
  rdfs: http://www.w3.org/2000/01/rdf-schema#

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Role/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Role/schema.yaml)


# JSON-LD Context

```jsonld
{
  "@context": {
    "type": "@type",
    "id": "@id",
    "label": "rdfs:label",
    "role_of": {
      "@id": "bfo:0000081",
      "@type": "@id"
    },
    "realized_in": {
      "@id": "bfo:0000054",
      "@type": "@id"
    },
    "bfo": "http://purl.obolibrary.org/obo/BFO_",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "@version": 1.1
  }
}
```

You can find the full JSON-LD context here:
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Role/context.jsonld)

## Sources

* [BFO 2020 - Role](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/Role`

