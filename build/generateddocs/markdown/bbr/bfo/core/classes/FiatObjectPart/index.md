
# Fiat Object Part (Schema)

`ogc.bbr.bfo.core.classes.FiatObjectPart` *v2020*

BFO fiat object part class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# Fiat Object Part

## Description

(Elucidation) A fiat object part b is a material entity & such that if b exists then it is continuant part of some object c & demarcated from the remainder of c by one or more fiat surfaces

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000024
- **Identifier**: 024-BFO
- **Label**: fiat object part
- **SubClass Of**: BFO_0000040

## Examples

- The upper and lower lobes of the left lung
- the dorsal and ventral surfaces of the body
- the Western hemisphere of the Earth
- the FMA:regional parts of an intact human body

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000024](http://purl.obolibrary.org/obo/BFO_0000024)

## Examples

### Simple FiatObjectPart Example
#### json
```json
{
  "id": "http://example.org/fiatobjectpart/1",
  "type": "fiatobjectpart"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/FiatObjectPart/context.jsonld",
  "id": "http://example.org/fiatobjectpart/1",
  "type": "fiatobjectpart"
}
```

#### ttl
```ttl

<http://example.org/fiatobjectpart/1> a <file:///github/workspace/fiatobjectpart> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/FiatObjectPart
title: Fiat Object Part
description: BFO fiat object part (BFO_0000024)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: fiatobjectpart
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/FiatObjectPart/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/FiatObjectPart/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/FiatObjectPart/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/FiatObjectPart`

