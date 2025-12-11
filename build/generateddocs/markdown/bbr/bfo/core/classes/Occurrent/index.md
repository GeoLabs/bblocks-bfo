
# BFO Occurrent (Schema)

`ogc.bbr.bfo.core.classes.Occurrent` *v2020*

An occurrent is an entity that unfolds itself in time or it is the start or end of such an entity or it is a temporal or spatiotemporal region

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Occurrent

## Description

(Elucidation) An occurrent is an entity that unfolds itself in time or it is the start or end of such an entity or it is a temporal or spatiotemporal region

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000003
- **Identifier**: 077-BFO
- **Label**: occurrent
- **SubClass Of**: BFO_0000001

## Examples

- As for process, history, process boundary, spatiotemporal region, zero-dimensional temporal region, one-dimensional temporal region, temporal interval, temporal instant.

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000003](http://purl.obolibrary.org/obo/BFO_0000003)

## Examples

### Occurrent Example
#### json
```json
{
  "type": "Occurrent",
  "id": "http://example.org/occurrent/event-001",
  "label": "Example Event"
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Occurrent/context.jsonld",
  "type": "Occurrent",
  "id": "http://example.org/occurrent/event-001",
  "label": "Example Event"
}
```

#### ttl
```ttl
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/occurrent/event-001> a <file:///github/workspace/Occurrent> ;
    rdfs:label "Example Event" .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO Occurrent - an entity that unfolds in time
type: object
properties:
  type:
    type: string
    const: Occurrent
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

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Occurrent/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Occurrent/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/Occurrent/context.jsonld)

## Sources

* [BFO 2020 - Occurrent](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/Occurrent`

