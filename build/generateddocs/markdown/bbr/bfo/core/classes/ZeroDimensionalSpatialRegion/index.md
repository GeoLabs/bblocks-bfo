
# Zero-Dimensional Spatial Region (Schema)

`ogc.bbr.bfo.core.classes.ZeroDimensionalSpatialRegion` *v2020*

BFO zero-dimensional spatial region class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# Zero-Dimensional Spatial Region

## Description

(Elucidation) A zero-dimensional spatial region is one or a collection of more than one spatially disjoint points in space

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000018
- **Identifier**: 018-BFO
- **Label**: zero-dimensional spatial region
- **SubClass Of**: BFO_0000006

## Examples

- The spatial region occupied at some time instant by the North Pole

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000018](http://purl.obolibrary.org/obo/BFO_0000018)

## Examples

### Simple ZeroDimensionalSpatialRegion Example
#### json
```json
{
  "id": "http://example.org/zerodimensionalspatialregion/1",
  "type": "zerodimensionalspatialregion"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ZeroDimensionalSpatialRegion/context.jsonld",
  "id": "http://example.org/zerodimensionalspatialregion/1",
  "type": "zerodimensionalspatialregion"
}
```

#### ttl
```ttl

<http://example.org/zerodimensionalspatialregion/1> a <file:///github/workspace/zerodimensionalspatialregion> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/ZeroDimensionalSpatialRegion
title: Zero-Dimensional Spatial Region
description: BFO zero-dimensional spatial region (BFO_0000018)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: zerodimensionalspatialregion
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ZeroDimensionalSpatialRegion/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ZeroDimensionalSpatialRegion/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ZeroDimensionalSpatialRegion/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/ZeroDimensionalSpatialRegion`

