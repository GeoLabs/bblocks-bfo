
# Three-Dimensional Spatial Region (Schema)

`ogc.bbr.bfo.core.classes.ThreeDimensionalSpatialRegion` *v2020*

BFO three-dimensional spatial region class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# Three-Dimensional Spatial Region

## Description

(Elucidation) A three-dimensional spatial region is a whole consisting of a spatial volume together with zero or more spatial volumes which may have spatial regions of lower dimension as parts

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000028
- **Identifier**: 028-BFO
- **Label**: three-dimensional spatial region
- **SubClass Of**: BFO_0000006

## Examples

- A cube-shaped region of space
- a sphere-shaped region of space
- the region of space occupied by all and only the planets in the solar system at some point in time

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000028](http://purl.obolibrary.org/obo/BFO_0000028)

## Examples

### Simple ThreeDimensionalSpatialRegion Example
#### json
```json
{
  "id": "http://example.org/threedimensionalspatialregion/1",
  "type": "threedimensionalspatialregion"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ThreeDimensionalSpatialRegion/context.jsonld",
  "id": "http://example.org/threedimensionalspatialregion/1",
  "type": "threedimensionalspatialregion"
}
```

#### ttl
```ttl

<http://example.org/threedimensionalspatialregion/1> a <file:///github/workspace/threedimensionalspatialregion> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/ThreeDimensionalSpatialRegion
title: Three-Dimensional Spatial Region
description: BFO three-dimensional spatial region (BFO_0000028)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: threedimensionalspatialregion
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ThreeDimensionalSpatialRegion/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ThreeDimensionalSpatialRegion/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ThreeDimensionalSpatialRegion/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/ThreeDimensionalSpatialRegion`

