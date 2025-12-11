
# BFO GenericDependent Continuant (Schema)

`ogc.bbr.bfo.core.classes.GenericDependentContinuant` *v2020*

An entity that exists in virtue of the fact that there is at least one of what may be multiple copies

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Generically Dependent Continuant

## Description

(Elucidation) A generically dependent continuant is an entity that exists in virtue of the fact that there is at least one of what may be multiple copies which is the content or the pattern that multiple copies would share

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000031
- **Identifier**: 074-BFO
- **Label**: generically dependent continuant
- **SubClass Of**: BFO_0000002

## Examples

- The pdf file on your laptop
- the pdf file that is a copy thereof on my laptop
- the sequence of this protein molecule
- the sequence that is a copy thereof in that protein molecule
- the content that is shared by a string of dots and dashes written on a page and the transmitted Morse code signal
- the content of a sentence
- an engineering blueprint

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000031](http://purl.obolibrary.org/obo/BFO_0000031)

## Examples

### GenericDependentContinuant Example
#### json
```json
{
  "type": "GenericDependentContinuant",
  "id": "http://example.org/genericdependentcontinuant/001",
  "label": "Example GenericDependentContinuant"
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/GenericDependentContinuant/context.jsonld",
  "type": "GenericDependentContinuant",
  "id": "http://example.org/genericdependentcontinuant/001",
  "label": "Example GenericDependentContinuant"
}
```

#### ttl
```ttl
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/genericdependentcontinuant/001> a <file:///github/workspace/GenericDependentContinuant> ;
    rdfs:label "Example GenericDependentContinuant" .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO GenericDependentContinuant - generically dependent continuant
type: object
properties:
  type:
    type: string
    const: GenericDependentContinuant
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

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/GenericDependentContinuant/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/GenericDependentContinuant/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/GenericDependentContinuant/context.jsonld)

## Sources

* [BFO 2020 - GenericDependentContinuant](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/GenericDependentContinuant`

