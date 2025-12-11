
# BFO Independent Continuant (Schema)

`ogc.bbr.bfo.core.classes.IndependentContinuant` *v2020*

An independent continuant that is a bearer of qualities and roles

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Independent Continuant

## Description

b is an independent continuant =Def b is a continuant & there is no c such that b specifically depends on c or b generically depends on c

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000004
- **Identifier**: 017-BFO
- **Label**: independent continuant
- **SubClass Of**: BFO_0000002

## Examples

- An atom
- a molecule
- an organism
- a heart
- a chair
- the bottom right portion of a human torso
- a leg
- the interior of your mouth
- a spatial region
- an orchestra

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000004](http://purl.obolibrary.org/obo/BFO_0000004)

## Examples

### IndependentContinuant Example
#### json
```json
{
  "type": "IndependentContinuant",
  "id": "http://example.org/independentcontinuant/001",
  "label": "Example IndependentContinuant"
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/IndependentContinuant/context.jsonld",
  "type": "IndependentContinuant",
  "id": "http://example.org/independentcontinuant/001",
  "label": "Example IndependentContinuant"
}
```

#### ttl
```ttl
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/independentcontinuant/001> a <file:///github/workspace/IndependentContinuant> ;
    rdfs:label "Example IndependentContinuant" .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO IndependentContinuant - independent continuant
type: object
properties:
  type:
    type: string
    const: IndependentContinuant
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

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/IndependentContinuant/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/IndependentContinuant/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/IndependentContinuant/context.jsonld)

## Sources

* [BFO 2020 - IndependentContinuant](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/IndependentContinuant`

