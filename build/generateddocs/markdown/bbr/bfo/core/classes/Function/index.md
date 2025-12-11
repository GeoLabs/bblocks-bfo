
# BFO Function (Schema)

`ogc.bbr.bfo.core.classes.Function` *v2020*

A disposition that exists in virtue of the bearer's physical make-up

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Function

## Description

(Elucidation) A function is a disposition that exists in virtue of its bearer's physical make-up & this physical make-up is something the bearer possesses because it came into being either through evolution (in the case of natural biological entities) or through intentional design (in the case of artefacts) in order to realize processes of a certain sort

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000034
- **Identifier**: 064-BFO
- **Label**: function
- **SubClass Of**: BFO_0000016

## Examples

- The function of a hammer to drive in nails
- the function of a heart pacemaker to regulate the beating of a heart through electricity

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000034](http://purl.obolibrary.org/obo/BFO_0000034)

## Examples

### Function Example
#### json
```json
{
  "type": "Function",
  "id": "http://example.org/function/001",
  "label": "Example Function"
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Function/context.jsonld",
  "type": "Function",
  "id": "http://example.org/function/001",
  "label": "Example Function"
}
```

#### ttl
```ttl
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/function/001> a <file:///github/workspace/Function> ;
    rdfs:label "Example Function" .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO Function - function
type: object
properties:
  type:
    type: string
    const: Function
    x-jsonld-id: '@type'
  id:
    type: string
    format: uri
    x-jsonld-id: '@id'
  label:
    type: string
    x-jsonld-id: http://www.w3.org/2000/01/rdf-schema#label
required:
- type
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_
  rdfs: http://www.w3.org/2000/01/rdf-schema#

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Function/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Function/schema.yaml)


# JSON-LD Context

```jsonld
{
  "@context": {
    "type": "@type",
    "id": "@id",
    "label": "rdfs:label",
    "bfo": "http://purl.obolibrary.org/obo/BFO_",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "@version": 1.1
  }
}
```

You can find the full JSON-LD context here:
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Function/context.jsonld)

## Sources

* [BFO 2020 - Function](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/Function`

