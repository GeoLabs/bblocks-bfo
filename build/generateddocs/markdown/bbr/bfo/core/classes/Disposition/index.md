
# BFO Disposition (Schema)

`ogc.bbr.bfo.core.classes.Disposition` *v2020*

A realizable entity that essentially causes a specific process or transformation

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Disposition

## Description

(Elucidation) A disposition b is a realizable entity such that if b ceases to exist then its bearer is physically changed & b's realization occurs when and because this bearer is in some special physical circumstances & this realization occurs in virtue of the bearer's physical make-up

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000016
- **Identifier**: 062-BFO
- **Label**: disposition
- **SubClass Of**: BFO_0000017

## Examples

- An atom of element X has the disposition to decay to an atom of element Y
- the cell wall is disposed to transport cellular material through endocytosis and exocytosis
- certain people have a predisposition to colon cancer
- children are innately disposed to categorize objects in certain ways

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000016](http://purl.obolibrary.org/obo/BFO_0000016)

## Examples

### Disposition Example
#### json
```json
{
  "type": "Disposition",
  "id": "http://example.org/disposition/001",
  "label": "Example Disposition"
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Disposition/context.jsonld",
  "type": "Disposition",
  "id": "http://example.org/disposition/001",
  "label": "Example Disposition"
}
```

#### ttl
```ttl
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/disposition/001> a <file:///github/workspace/Disposition> ;
    rdfs:label "Example Disposition" .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO Disposition - disposition
type: object
properties:
  type:
    type: string
    const: Disposition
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

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Disposition/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Disposition/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Disposition/context.jsonld)

## Sources

* [BFO 2020 - Disposition](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/Disposition`

