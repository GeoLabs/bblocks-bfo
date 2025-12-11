
# BFO Quality (Schema)

`ogc.bbr.bfo.core.classes.Quality` *v2020*

A quality is a specifically dependent continuant that does not require any further process in order to be realized

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Quality

## Description

(Elucidation) A quality is a specifically dependent continuant that, in contrast to roles and dispositions, does not require any further process in order to be realized

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000019
- **Identifier**: 055-BFO
- **Label**: quality
- **SubClass Of**: BFO_0000020

## Examples

- The colour of a tomato
- the ambient temperature of this portion of air
- the length of the circumference of your waist
- the shape of your nose
- the shape of your nostril
- the mass of this piece of gold

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000019](http://purl.obolibrary.org/obo/BFO_0000019)

## Examples

### Quality Example
#### json
```json
{
  "type": "Quality",
  "id": "http://example.org/quality/color-001",
  "label": "red color",
  "quality_of": "http://example.org/object/tomato-001"
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Quality/context.jsonld",
  "type": "Quality",
  "id": "http://example.org/quality/color-001",
  "label": "red color",
  "quality_of": "http://example.org/object/tomato-001"
}
```

#### ttl
```ttl
@prefix ns1: <http://purl.obolibrary.org/obo/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/quality/color-001> a <file:///github/workspace/Quality> ;
    rdfs:label "red color" ;
    ns1:BFO_0000080 <http://example.org/object/tomato-001> .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO Quality - a specifically dependent continuant
type: object
properties:
  type:
    type: string
    const: Quality
    x-jsonld-id: '@type'
  id:
    type: string
    format: uri
    x-jsonld-id: '@id'
  label:
    type: string
    x-jsonld-id: http://www.w3.org/2000/01/rdf-schema#label
  quality_of:
    type: string
    format: uri
    description: Entity in which this quality inheres
    x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000080
    x-jsonld-type: '@id'
required:
- type
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_
  rdfs: http://www.w3.org/2000/01/rdf-schema#

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Quality/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Quality/schema.yaml)


# JSON-LD Context

```jsonld
{
  "@context": {
    "type": "@type",
    "id": "@id",
    "label": "rdfs:label",
    "quality_of": {
      "@id": "bfo:0000080",
      "@type": "@id"
    },
    "bfo": "http://purl.obolibrary.org/obo/BFO_",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "@version": 1.1
  }
}
```

You can find the full JSON-LD context here:
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Quality/context.jsonld)

## Sources

* [BFO 2020 - Quality](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/Quality`

