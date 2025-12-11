
# Zero-Dimensional Temporal Region (Schema)

`ogc.bbr.bfo.core.classes.ZeroDimensionalTemporalRegion` *v2020*

BFO zero-dimensional temporal region class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# Zero-Dimensional Temporal Region

## Description

(Elucidation) A zero-dimensional temporal region is a temporal region that is a whole consisting of one or more separated temporal instants as parts

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000148
- **Identifier**: 148-BFO
- **Label**: zero-dimensional temporal region
- **SubClass Of**: BFO_0000008

## Examples

- A temporal region that is occupied by a process boundary
- the moment at which a finger is detached in an industrial accident

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000148](http://purl.obolibrary.org/obo/BFO_0000148)

## Examples

### Simple ZeroDimensionalTemporalRegion Example
#### json
```json
{
  "id": "http://example.org/zerodimensionaltemporalregion/1",
  "type": "zerodimensionaltemporalregion"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ZeroDimensionalTemporalRegion/context.jsonld",
  "id": "http://example.org/zerodimensionaltemporalregion/1",
  "type": "zerodimensionaltemporalregion"
}
```

#### ttl
```ttl

<http://example.org/zerodimensionaltemporalregion/1> a <file:///github/workspace/zerodimensionaltemporalregion> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/ZeroDimensionalTemporalRegion
title: Zero-Dimensional Temporal Region
description: BFO zero-dimensional temporal region (BFO_0000148)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: zerodimensionaltemporalregion
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ZeroDimensionalTemporalRegion/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ZeroDimensionalTemporalRegion/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ZeroDimensionalTemporalRegion/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/ZeroDimensionalTemporalRegion`

