
# Object (Schema)

`ogc.bbr.bfo.core.classes.Object` *v2020*

BFO object class

[*Status*](http://www.opengis.net/def/status): Stable

## Description

# Object

## Description

(Elucidation) An object is a material entity which manifests causal unity & is of a type instances of which are maximal relative to the sort of causal unity manifested

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000030
- **Identifier**: 030-BFO
- **Label**: object
- **SubClass Of**: BFO_0000040

## Examples

- An organism; a fish tank; a planet; a laptop; a valve; a block of marble; an ice cube

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000030](http://purl.obolibrary.org/obo/BFO_0000030)

## Examples

### Simple Object Example
#### json
```json
{
  "id": "http://example.org/object/1",
  "type": "object"
}
```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Object/context.jsonld",
  "id": "http://example.org/object/1",
  "type": "object"
}
```

#### ttl
```ttl

<http://example.org/object/1> a <file:///github/workspace/object> .


```

## Schema

```yaml
$schema: http://json-schema.org/draft-07/schema#
$id: https://ogcincubator.github.io/bblocks-bfo/core/classes/Object
title: Object
description: BFO object (BFO_0000030)
type: object
properties:
  id:
    type: string
    x-jsonld-id: '@id'
  type:
    const: object
    x-jsonld-id: '@type'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Object/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Object/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Object/context.jsonld)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/Object`

