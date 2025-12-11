
# Temporal Interval (Schema)

`ogc.bbr.bfo.core.classes.TemporalInterval` *v2020*

BFO temporal interval class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# Temporal Interval

## Description

(Elucidation) A temporal interval is a one-dimensional temporal region that is continuous, thus without gaps or breaks

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000202
- **Identifier**: 202-BFO
- **Label**: temporal interval
- **SubClass Of**: BFO_0000038

## Examples

- The year 2018.

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000202](http://purl.obolibrary.org/obo/BFO_0000202)

## Examples

### Simple TemporalInterval Example
#### json
```json
{
  "id": "http://example.org/temporalinterval/1",
  "type": "temporalinterval"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TemporalInterval/context.jsonld",
  "id": "http://example.org/temporalinterval/1",
  "type": "temporalinterval"
}
```

#### ttl
```ttl

<http://example.org/temporalinterval/1> a <file:///github/workspace/temporalinterval> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/TemporalInterval
title: Temporal Interval
description: BFO temporal interval (BFO_0000202)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: temporalinterval
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TemporalInterval/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TemporalInterval/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/TemporalInterval/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/TemporalInterval`

