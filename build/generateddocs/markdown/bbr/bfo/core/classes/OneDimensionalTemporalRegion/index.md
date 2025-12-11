
# One-Dimensional Temporal Region (Schema)

`ogc.bbr.bfo.core.classes.OneDimensionalTemporalRegion` *v2020*

BFO one-dimensional temporal region class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# Onedimensionaltemporalregion

## Description

BFO OneDimensionalTemporalRegion

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000038
- **Identifier**: 038-BFO
- **Label**: OneDimensionalTemporalRegion
- **SubClass Of**: BFO_0000008

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000038](http://purl.obolibrary.org/obo/BFO_0000038)

## Examples

### Simple OneDimensionalTemporalRegion Example
#### json
```json
{
  "id": "http://example.org/onedimensionaltemporalregion/1",
  "type": "onedimensionaltemporalregion"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/OneDimensionalTemporalRegion/context.jsonld",
  "id": "http://example.org/onedimensionaltemporalregion/1",
  "type": "onedimensionaltemporalregion"
}
```

#### ttl
```ttl

<http://example.org/onedimensionaltemporalregion/1> a <file:///github/workspace/onedimensionaltemporalregion> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/OneDimensionalTemporalRegion
title: One-Dimensional Temporal Region
description: BFO one-dimensional temporal region (BFO_0000038)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: onedimensionaltemporalregion
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/OneDimensionalTemporalRegion/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/OneDimensionalTemporalRegion/schema.yaml)


# JSON-LD Context

```jsonld
{
  "@context": {
    "id": "@id",
    "type": "@type",
    "bfo": "http://purl.obolibrary.org/obo/BFO_",
    "@version": 1.1
  }
}
```

You can find the full JSON-LD context here:
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/OneDimensionalTemporalRegion/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/OneDimensionalTemporalRegion`

