
# BFO SpecificallyDependent Continuant (Schema)

`ogc.bbr.bfo.core.classes.SpecificallyDependentContinuant` *v2020*

A continuant that inheres in or is borne by other entities

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Specifically Dependent Continuant

## Description

b is a specifically dependent continuant =Def b is a continuant & there is some independent continuant c which is not a spatial region & which is such that b specifically depends on c

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000020
- **Identifier**: 050-BFO
- **Label**: specifically dependent continuant
- **SubClass Of**: BFO_0000002

## Examples

- (with multiple bearers) John&apos
- s love for Mary
- the ownership relation between John and this statue
- the relation of authority between John and his subordinates
- (with one bearer) The mass of this tomato
- the pink colour of a medium rare piece of grilled filet mignon at its centre
- the smell of this portion of mozzarella
- the disposition of this fish to decay
- the role of being a doctor
- the function of this heart to pump blood
- the shape of this hole

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000020](http://purl.obolibrary.org/obo/BFO_0000020)

## Examples

### SpecificallyDependentContinuant Example
#### json
```json
{
  "type": "SpecificallyDependentContinuant",
  "id": "http://example.org/specificallydependentcontinuant/001",
  "label": "Example SpecificallyDependentContinuant"
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/SpecificallyDependentContinuant/context.jsonld",
  "type": "SpecificallyDependentContinuant",
  "id": "http://example.org/specificallydependentcontinuant/001",
  "label": "Example SpecificallyDependentContinuant"
}
```

#### ttl
```ttl
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/specificallydependentcontinuant/001> a <file:///github/workspace/SpecificallyDependentContinuant> ;
    rdfs:label "Example SpecificallyDependentContinuant" .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO SpecificallyDependentContinuant - specifically dependent continuant
type: object
properties:
  type:
    type: string
    const: SpecificallyDependentContinuant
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

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/SpecificallyDependentContinuant/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/SpecificallyDependentContinuant/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/SpecificallyDependentContinuant/context.jsonld)

## Sources

* [BFO 2020 - SpecificallyDependentContinuant](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/SpecificallyDependentContinuant`

