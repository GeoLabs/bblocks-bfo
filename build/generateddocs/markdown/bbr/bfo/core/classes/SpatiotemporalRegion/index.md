
# BFO Spatiotemporal Region (Schema)

`ogc.bbr.bfo.core.classes.SpatiotemporalRegion` *v2020*

A spatiotemporal region is an occurrent that is an occurrent part of spacetime

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Spatiotemporal Region

## Description

(Elucidation) A spatiotemporal region is an occurrent that is an occurrent part of spacetime

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000011
- **Identifier**: 095-BFO
- **Label**: spatiotemporal region
- **SubClass Of**: BFO_0000003

## Examples

- The spatiotemporal region occupied by the development of a cancer tumour
- the spatiotemporal region occupied by an orbiting satellite

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000011](http://purl.obolibrary.org/obo/BFO_0000011)

## Examples

### SpatiotemporalRegion Example
#### json
```json
{
  "type": "SpatiotemporalRegion",
  "id": "http://example.org/spatiotemporalregion/001",
  "label": "Example SpatiotemporalRegion"
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/SpatiotemporalRegion/context.jsonld",
  "type": "SpatiotemporalRegion",
  "id": "http://example.org/spatiotemporalregion/001",
  "label": "Example SpatiotemporalRegion"
}
```

#### ttl
```ttl
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/spatiotemporalregion/001> a <file:///github/workspace/SpatiotemporalRegion> ;
    rdfs:label "Example SpatiotemporalRegion" .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO SpatiotemporalRegion - spatiotemporal region
type: object
properties:
  type:
    type: string
    const: SpatiotemporalRegion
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

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/SpatiotemporalRegion/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/SpatiotemporalRegion/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/SpatiotemporalRegion/context.jsonld)

## Sources

* [BFO 2020 - SpatiotemporalRegion](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/SpatiotemporalRegion`

