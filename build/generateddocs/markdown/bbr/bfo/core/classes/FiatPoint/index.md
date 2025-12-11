
# Fiat Point (Schema)

`ogc.bbr.bfo.core.classes.FiatPoint` *v2020*

BFO fiat point class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# Fiat Point

## Description

(Elucidation) A fiat point is a zero-dimensional continuant fiat boundary that consists of a single point

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000147
- **Identifier**: 147-BFO
- **Label**: fiat point
- **SubClass Of**: BFO_0000140

## Examples

- The geographic North Pole
- the quadripoint where the boundaries of Colorado, Utah, New Mexico and Arizona meet
- the point of origin of some spatial coordinate system

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000147](http://purl.obolibrary.org/obo/BFO_0000147)

## Examples

### Simple FiatPoint Example
#### json
```json
{
  "id": "http://example.org/fiatpoint/1",
  "type": "fiatpoint"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/FiatPoint/context.jsonld",
  "id": "http://example.org/fiatpoint/1",
  "type": "fiatpoint"
}
```

#### ttl
```ttl

<http://example.org/fiatpoint/1> a <file:///github/workspace/fiatpoint> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/FiatPoint
title: Fiat Point
description: BFO fiat point (BFO_0000147)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: fiatpoint
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/FiatPoint/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/FiatPoint/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/FiatPoint/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/FiatPoint`

