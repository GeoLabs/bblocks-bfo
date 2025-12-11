
# Fiat Surface (Schema)

`ogc.bbr.bfo.core.classes.FiatSurface` *v2020*

BFO fiat surface class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# Fiat Surface

## Description

(Elucidation) A fiat surface is a two-dimensional continuant fiat boundary that is self-connected

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000146
- **Identifier**: 146-BFO
- **Label**: fiat surface
- **SubClass Of**: BFO_0000140

## Examples

- The surface of the Earth; the plane separating the smoking from the non-smoking zone in a restaurant

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000146](http://purl.obolibrary.org/obo/BFO_0000146)

## Examples

### Simple FiatSurface Example
#### json
```json
{
  "id": "http://example.org/fiatsurface/1",
  "type": "fiatsurface"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/FiatSurface/context.jsonld",
  "id": "http://example.org/fiatsurface/1",
  "type": "fiatsurface"
}
```

#### ttl
```ttl

<http://example.org/fiatsurface/1> a <file:///github/workspace/fiatsurface> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/FiatSurface
title: Fiat Surface
description: BFO fiat surface (BFO_0000146)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: fiatsurface
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/FiatSurface/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/FiatSurface/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/FiatSurface/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/FiatSurface`

