
# Continuant Fiat Boundary (Schema)

`ogc.bbr.bfo.core.classes.ContinuantFiatBoundary` *v2020*

BFO continuant fiat boundary class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# Continuant Fiat Boundary

## Description

(Elucidation) A continuant fiat boundary b is an immaterial entity that is of zero, one or two dimensions & such that there is no time t when b has a spatial region as continuant part & whose location is determined in relation to some material entity

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000140
- **Identifier**: 140-BFO
- **Label**: continuant fiat boundary
- **SubClass Of**: BFO_0000141

## Examples

- As for fiat point, fiat line, fiat surface

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000140](http://purl.obolibrary.org/obo/BFO_0000140)

## Examples

### Simple ContinuantFiatBoundary Example
#### json
```json
{
  "id": "http://example.org/continuantfiatboundary/1",
  "type": "continuantfiatboundary"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ContinuantFiatBoundary/context.jsonld",
  "id": "http://example.org/continuantfiatboundary/1",
  "type": "continuantfiatboundary"
}
```

#### ttl
```ttl

<http://example.org/continuantfiatboundary/1> a <file:///github/workspace/continuantfiatboundary> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/ContinuantFiatBoundary
title: Continuant Fiat Boundary
description: BFO continuant fiat boundary (BFO_0000140)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: continuantfiatboundary
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ContinuantFiatBoundary/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ContinuantFiatBoundary/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ContinuantFiatBoundary/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/ContinuantFiatBoundary`

