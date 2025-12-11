
# Spatial Region (Schema)

`ogc.bbr.bfo.core.classes.SpatialRegion` *v2020*

BFO spatial region class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# Spatial Region

## Description

(Elucidation) A spatial region is a continuant entity that is a continuant part of the spatial projection of a portion of spacetime at a given time

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000006
- **Identifier**: 006-BFO
- **Label**: spatial region
- **SubClass Of**: BFO_0000141

## Examples

- As for zero-dimensional spatial region, one-dimensional spatial region, two-dimensional spatial region, three-dimensional spatial region

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000006](http://purl.obolibrary.org/obo/BFO_0000006)

## Examples

### Simple SpatialRegion Example
#### json
```json
{
  "id": "http://example.org/spatialregion/1",
  "type": "spatialregion"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/SpatialRegion/context.jsonld",
  "id": "http://example.org/spatialregion/1",
  "type": "spatialregion"
}
```

#### ttl
```ttl

<http://example.org/spatialregion/1> a <file:///github/workspace/spatialregion> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/SpatialRegion
title: Spatial Region
description: BFO spatial region (BFO_0000006)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: spatialregion
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/SpatialRegion/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/SpatialRegion/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/SpatialRegion/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/SpatialRegion`

