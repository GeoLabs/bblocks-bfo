
# BFO Immaterial Entity (Schema)

`ogc.bbr.bfo.core.classes.ImmaterialEntity` *v2020*

An independent continuant that is not a material entity

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Immaterial Entity

## Description

b is an immaterial entity =Def b is an independent continuant which is such that there is no time t when it has a material entity as continuant part

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000141
- **Identifier**: 028-BFO
- **Label**: immaterial entity
- **SubClass Of**: BFO_0000004

## Examples

- As for fiat point, fiat line, fiat surface, site

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000141](http://purl.obolibrary.org/obo/BFO_0000141)

## Examples

### ImmaterialEntity Example
#### json
```json
{
  "type": "ImmaterialEntity",
  "id": "http://example.org/immaterialentity/001",
  "label": "Example ImmaterialEntity"
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ImmaterialEntity/context.jsonld",
  "type": "ImmaterialEntity",
  "id": "http://example.org/immaterialentity/001",
  "label": "Example ImmaterialEntity"
}
```

#### ttl
```ttl
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/immaterialentity/001> a <file:///github/workspace/ImmaterialEntity> ;
    rdfs:label "Example ImmaterialEntity" .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO ImmaterialEntity - immaterial entity
type: object
properties:
  type:
    type: string
    const: ImmaterialEntity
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

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ImmaterialEntity/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ImmaterialEntity/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ImmaterialEntity/context.jsonld)

## Sources

* [BFO 2020 - ImmaterialEntity](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/ImmaterialEntity`

