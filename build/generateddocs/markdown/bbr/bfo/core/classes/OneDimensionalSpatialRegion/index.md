
# One-Dimensional Spatial Region (Schema)

`ogc.bbr.bfo.core.classes.OneDimensionalSpatialRegion` *v2020*

BFO one-dimensional spatial region class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# Onedimensionalspatialregion

## Description

BFO OneDimensionalSpatialRegion

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000026
- **Identifier**: 026-BFO
- **Label**: OneDimensionalSpatialRegion
- **SubClass Of**: BFO_0000006

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000026](http://purl.obolibrary.org/obo/BFO_0000026)

## Examples

### Simple OneDimensionalSpatialRegion Example
#### json
```json
{
  "id": "http://example.org/onedimensionalspatialregion/1",
  "type": "onedimensionalspatialregion"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/OneDimensionalSpatialRegion/context.jsonld",
  "id": "http://example.org/onedimensionalspatialregion/1",
  "type": "onedimensionalspatialregion"
}
```

#### ttl
```ttl

<http://example.org/onedimensionalspatialregion/1> a <file:///github/workspace/onedimensionalspatialregion> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/OneDimensionalSpatialRegion
title: One-Dimensional Spatial Region
description: BFO one-dimensional spatial region (BFO_0000026)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: onedimensionalspatialregion
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/OneDimensionalSpatialRegion/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/OneDimensionalSpatialRegion/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/OneDimensionalSpatialRegion/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/OneDimensionalSpatialRegion`

