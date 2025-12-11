
# Two-Dimensional Continuant Fiat Boundary (Schema)

`ogc.bbr.bfo.core.classes.TwoDimensionalContinuantFiatBoundary` *v2020*

BFO two-dimensional continuant fiat boundary class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# Twodimensionalcontinuantfiatboundary

## Description

BFO TwoDimensionalContinuantFiatBoundary

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000142
- **Identifier**: 142-BFO
- **Label**: TwoDimensionalContinuantFiatBoundary
- **SubClass Of**: BFO_0000140

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000142](http://purl.obolibrary.org/obo/BFO_0000142)

## Examples

### Simple TwoDimensionalContinuantFiatBoundary Example
#### json
```json
{
  "id": "http://example.org/twodimensionalcontinuantfiatboundary/1",
  "type": "twodimensionalcontinuantfiatboundary"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TwoDimensionalContinuantFiatBoundary/context.jsonld",
  "id": "http://example.org/twodimensionalcontinuantfiatboundary/1",
  "type": "twodimensionalcontinuantfiatboundary"
}
```

#### ttl
```ttl

<http://example.org/twodimensionalcontinuantfiatboundary/1> a <file:///github/workspace/twodimensionalcontinuantfiatboundary> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/TwoDimensionalContinuantFiatBoundary
title: Two-Dimensional Continuant Fiat Boundary
description: BFO two-dimensional continuant fiat boundary (BFO_0000142)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: twodimensionalcontinuantfiatboundary
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TwoDimensionalContinuantFiatBoundary/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TwoDimensionalContinuantFiatBoundary/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TwoDimensionalContinuantFiatBoundary/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/TwoDimensionalContinuantFiatBoundary`

