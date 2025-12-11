
# Relational Quality (Schema)

`ogc.bbr.bfo.core.classes.RelationalQuality` *v2020*

BFO relational quality class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# Relational Quality

## Description

b is a relational quality =Def b is a quality & there exists c and d such that c and d are not identical & b specifically depends on c & b specifically depends on d

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000145
- **Identifier**: 145-BFO
- **Label**: relational quality
- **SubClass Of**: BFO_0000019

## Examples

- A marriage bond; an instance of love; an obligation between one person and another

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000145](http://purl.obolibrary.org/obo/BFO_0000145)

## Examples

### Simple RelationalQuality Example
#### json
```json
{
  "id": "http://example.org/relationalquality/1",
  "type": "relationalquality"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/RelationalQuality/context.jsonld",
  "id": "http://example.org/relationalquality/1",
  "type": "relationalquality"
}
```

#### ttl
```ttl

<http://example.org/relationalquality/1> a <file:///github/workspace/relationalquality> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/RelationalQuality
title: Relational Quality
description: BFO relational quality (BFO_0000145)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: relationalquality
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/RelationalQuality/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/RelationalQuality/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/RelationalQuality/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/RelationalQuality`

