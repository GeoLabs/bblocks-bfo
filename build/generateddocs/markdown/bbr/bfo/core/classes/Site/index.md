
# BFO Site (Schema)

`ogc.bbr.bfo.core.classes.Site` *v2020*

A three-dimensional immaterial entity whose boundaries are determined by a material entity

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Site

## Description

BFO Site

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000029
- **Identifier**: 034-BFO
- **Label**: Site
- **SubClass Of**: BFO_0000141

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000029](http://purl.obolibrary.org/obo/BFO_0000029)

## Examples

### Site Example
#### json
```json
{
  "type": "Site",
  "id": "http://example.org/site/001",
  "label": "Example Site"
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Site/context.jsonld",
  "type": "Site",
  "id": "http://example.org/site/001",
  "label": "Example Site"
}
```

#### ttl
```ttl
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/site/001> a <file:///github/workspace/Site> ;
    rdfs:label "Example Site" .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO Site - site
type: object
properties:
  type:
    type: string
    const: Site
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

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Site/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Site/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Site/context.jsonld)

## Sources

* [BFO 2020 - Site](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/Site`

