
# Temporal Instant (Schema)

`ogc.bbr.bfo.core.classes.TemporalInstant` *v2020*

BFO temporal instant class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# Temporal Instant

## Description

(Elucidation) A temporal instant is a zero-dimensional temporal region that has no proper temporal part

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000203
- **Identifier**: 203-BFO
- **Label**: temporal instant
- **SubClass Of**: BFO_0000148

## Examples

- The millennium

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000203](http://purl.obolibrary.org/obo/BFO_0000203)

## Examples

### Simple TemporalInstant Example
#### json
```json
{
  "id": "http://example.org/temporalinstant/1",
  "type": "temporalinstant"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TemporalInstant/context.jsonld",
  "id": "http://example.org/temporalinstant/1",
  "type": "temporalinstant"
}
```

#### ttl
```ttl

<http://example.org/temporalinstant/1> a <file:///github/workspace/temporalinstant> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/TemporalInstant
title: Temporal Instant
description: BFO temporal instant (BFO_0000203)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: temporalinstant
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TemporalInstant/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TemporalInstant/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TemporalInstant/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/TemporalInstant`

