
# BFO Process Boundary (Schema)

`ogc.bbr.bfo.core.classes.ProcessBoundary` *v2020*

A process boundary is a temporal part of a process on the instant at which the process starts or ends

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Processboundary

## Description

BFO ProcessBoundary

## BFO Specification

- **IRI**: http://purl.obolibrary.org/obo/BFO_0000035
- **Identifier**: 084-BFO
- **Label**: ProcessBoundary
- **SubClass Of**: BFO_0000003

## References

- [BFO 2020 Specification](https://basic-formal-ontology.org/bfo-2020.html)
- [OBO Foundry BFO_0000035](http://purl.obolibrary.org/obo/BFO_0000035)

## Examples

### Process Boundary Example
#### json
```json
{
  "type": "ProcessBoundary",
  "id": "http://example.org/process-boundary/birth-001",
  "label": "Birth of John Doe"
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ProcessBoundary/context.jsonld",
  "type": "ProcessBoundary",
  "id": "http://example.org/process-boundary/birth-001",
  "label": "Birth of John Doe"
}
```

#### ttl
```ttl
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/process-boundary/birth-001> a <file:///github/workspace/ProcessBoundary> ;
    rdfs:label "Birth of John Doe" .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: BFO Process Boundary - a temporal part of a process at its start or end
type: object
properties:
  type:
    type: string
    const: ProcessBoundary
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

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ProcessBoundary/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ProcessBoundary/schema.yaml)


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
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/classes/ProcessBoundary/context.jsonld)

## Sources

* [BFO 2020 - Process Boundary](https://github.com/BFO-ontology/BFO-2020)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core/classes/ProcessBoundary`

