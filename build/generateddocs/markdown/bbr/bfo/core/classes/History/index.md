
# History (Schema)

`ogc.bbr.bfo.core.classes.History` *v2020*

BFO history class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# History

## Description

(Elucidation) A history is a process that is the sum of the totality of processes taking place in the spatiotemporal region occupied by the material part of a material entity

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000182
- **Identifier**: 182-BFO
- **Label**: history
- **SubClass Of**: BFO_0000015

## Examples

- The life of an organism from the beginning to the end of its existence

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000182](http://purl.obolibrary.org/obo/BFO_0000182)

## Examples

### Simple History Example
#### json
```json
{
  "id": "http://example.org/history/1",
  "type": "history"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/History/context.jsonld",
  "id": "http://example.org/history/1",
  "type": "history"
}
```

#### ttl
```ttl

<http://example.org/history/1> a <file:///github/workspace/history> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/History
title: History
description: BFO history (BFO_0000182)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: history
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/History/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/History/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/History/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/History`

