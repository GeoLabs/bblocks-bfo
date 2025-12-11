
# Object Aggregate (Schema)

`ogc.bbr.bfo.core.classes.ObjectAggregate` *v2020*

BFO object aggregate class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# Object Aggregate

## Description

(Elucidation) An object aggregate is a material entity consisting exactly of a plurality (≥1) of objects as member parts which together form a unit

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000027
- **Identifier**: 027-BFO
- **Label**: object aggregate
- **SubClass Of**: BFO_0000040

## Examples

- The aggregate of the musicians in a symphony orchestra and their instruments
- the aggregate of bearings in a constant velocity axle joint
- the nitrogen atoms in the atmosphere
- a collection of cells in a blood biobank

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000027](http://purl.obolibrary.org/obo/BFO_0000027)

## Examples

### Simple ObjectAggregate Example
#### json
```json
{
  "id": "http://example.org/objectaggregate/1",
  "type": "objectaggregate"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ObjectAggregate/context.jsonld",
  "id": "http://example.org/objectaggregate/1",
  "type": "objectaggregate"
}
```

#### ttl
```ttl

<http://example.org/objectaggregate/1> a <file:///github/workspace/objectaggregate> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/ObjectAggregate
title: Object Aggregate
description: BFO object aggregate (BFO_0000027)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: objectaggregate
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ObjectAggregate/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ObjectAggregate/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ObjectAggregate/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/ObjectAggregate`

