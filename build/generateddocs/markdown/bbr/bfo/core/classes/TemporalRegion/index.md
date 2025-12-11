
# BFO Temporal Region (Schema)

`ogc.bbr.bfo.core.classes.TemporalRegion` *v2020*

A temporal region is an occurrent over which processes can unfold

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Temporal Region

## Description

(Elucidation) A temporal region is an occurrent over which processes can unfold

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000008
- **Identifier**: 100-BFO
- **Label**: temporal region
- **SubClass Of**: BFO_0000003

## Examples

- As for zero-dimensional temporal region and one-dimensional temporal region

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000008](http://purl.obolibrary.org/obo/BFO_0000008)

## Examples

### TemporalRegion Example
#### json
```json
{
  "type": "TemporalRegion",
  "id": "http://example.org/temporalregion/001",
  "label": "Example TemporalRegion"
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TemporalRegion/context.jsonld",
  "type": "TemporalRegion",
  "id": "http://example.org/temporalregion/001",
  "label": "Example TemporalRegion"
}
```

#### ttl
```ttl
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/temporalregion/001> a <file:///github/workspace/TemporalRegion> ;
    rdfs:label "Example TemporalRegion" .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO TemporalRegion - temporal region
type: object
properties:
  type:
    type: string
    const: TemporalRegion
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

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TemporalRegion/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TemporalRegion/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TemporalRegion/context.jsonld)

## Sources

* [BFO 2020 - TemporalRegion](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/TemporalRegion`

