
# Two-Dimensional Spatial Region (Schema)

`ogc.bbr.bfo.core.classes.TwoDimensionalSpatialRegion` *v2020*

BFO two-dimensional spatial region class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# Twodimensionalspatialregion

## Description

BFO TwoDimensionalSpatialRegion

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000009
- **Identifier**: 009-BFO
- **Label**: TwoDimensionalSpatialRegion
- **SubClass Of**: BFO_0000006

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000009](http://purl.obolibrary.org/obo/BFO_0000009)

## Examples

### Simple TwoDimensionalSpatialRegion Example
#### json
```json
{
  "id": "http://example.org/twodimensionalspatialregion/1",
  "type": "twodimensionalspatialregion"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TwoDimensionalSpatialRegion/context.jsonld",
  "id": "http://example.org/twodimensionalspatialregion/1",
  "type": "twodimensionalspatialregion"
}
```

#### ttl
```ttl

<http://example.org/twodimensionalspatialregion/1> a <file:///github/workspace/twodimensionalspatialregion> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/TwoDimensionalSpatialRegion
title: Two-Dimensional Spatial Region
description: BFO two-dimensional spatial region (BFO_0000009)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: twodimensionalspatialregion
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TwoDimensionalSpatialRegion/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TwoDimensionalSpatialRegion/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TwoDimensionalSpatialRegion/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/TwoDimensionalSpatialRegion`

