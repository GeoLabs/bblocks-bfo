
# Basic Formal Ontology - Core (Schema)

`ogc.bbr.bfo.core` *v2020*

BFO Core Ontology (ISO/IEC 21838-2:2020) - A top-level ontology providing classes and relations common to all areas of scientific investigation.

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# Basic Formal Ontology (BFO) - Core

## Description

Basic Formal Ontology (BFO) is a top-level ontology conformant to the requirements specified in ISO/IEC 21838-1 for top-level ontologies. BFO contains classes and relations representing content common to all areas of scientific investigation, such as:

- **Entity**: The root class of all things
- **Continuant**: Entities that persist through time (objects, qualities, sites)
- **Occurrent**: Entities that occur or happen in time (processes, temporal regions)
- **Material Entity**: Physical entities like organisms, artifacts
- **Process**: Occurrent entities that unfold through time

BFO is used as a top-level architecture by numerous ontologies in:
- The Open Biomedical and Biomedical Ontologies (OBO) Foundry
- The Industrial Ontologies Foundry (IOF)  
- The Common Core Ontologies (CCO) suite

Ontologies conformant to BFO promote interoperability, standardization, and reuse among domain-level ontologies.

## Hierarchy

BFO organizes entities into two main branches:

```
Entity
├── Continuant
│   ├── Specifically Dependent Continuant
│   │   ├── Quality
│   │   ├── Realizable Entity
│   │   │   ├── Role
│   │   │   ├── Disposition
│   │   │   └── Function
│   ├── Generically Dependent Continuant
│   └── Independent Continuant
│       ├── Material Entity
│       ├── Immaterial Entity
│       └── Site
└── Occurrent
    ├── Process
    ├── Process Boundary
    ├── Temporal Region
    └── Spatiotemporal Region
```

## Standards Conformance

- **ISO/IEC 21838-2:2020**: Information technology — Top-level ontologies (TLO) — Part 2: Basic Formal Ontology (BFO)
- **OWL2**: Web Ontology Language implementation
- **Common Logic**: CLIF implementation for formal axiomatization

## References

- [BFO 2020 GitHub Repository](https://github.com/BFO-ontology/BFO-2020)
- [BFO Documentation](https://basic-formal-ontology.org/bfo-2020.html)
- [Building Ontologies with Basic Formal Ontology (MIT Press)](https://mitpress.mit.edu/9780262527811/building-ontologies-with-basic-formal-ontology/)
- [ISO/IEC 21838-2:2020 Standard](https://www.iso.org/standard/74572.html)

## License

BFO is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0).

## Development Team

- Barry Smith - SUNY Distinguished Professor of Philosophy, University at Buffalo
- Alan Ruttenberg - University at Buffalo
- John Beverley - Assistant Professor, University at Buffalo

## Examples

### Material Entity Example
#### json
```json
{
  "type": "MaterialEntity",
  "id": "http://example.org/organism/human-001",
  "label": "John Doe",
  "definition": "A particular human organism",
  "has_quality": [
    {
      "type": "Quality",
      "id": "http://example.org/quality/mass-001",
      "label": "mass of 75kg"
    }
  ],
  "has_role": [
    {
      "type": "Role",
      "id": "http://example.org/role/patient-001",
      "label": "patient role"
    }
  ],
  "participates_in": [
    {
      "type": "Process",
      "id": "http://example.org/process/surgery-001",
      "label": "surgical procedure"
    }
  ]
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/context.jsonld",
  "type": "MaterialEntity",
  "id": "http://example.org/organism/human-001",
  "label": "John Doe",
  "definition": "A particular human organism",
  "has_quality": [
    {
      "type": "Quality",
      "id": "http://example.org/quality/mass-001",
      "label": "mass of 75kg"
    }
  ],
  "has_role": [
    {
      "type": "Role",
      "id": "http://example.org/role/patient-001",
      "label": "patient role"
    }
  ],
  "participates_in": [
    {
      "type": "Process",
      "id": "http://example.org/process/surgery-001",
      "label": "surgical procedure"
    }
  ]
}
```

#### ttl
```ttl
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/organism/human-001> a obo:BFO_0000040 ;
    rdfs:label "John Doe" ;
    obo:BFO_0000056 <http://example.org/process/surgery-001> ;
    obo:BFO_0000086 <http://example.org/quality/mass-001> ;
    obo:BFO_0000087 <http://example.org/role/patient-001> ;
    obo:IAO_0000115 "A particular human organism" .

<http://example.org/process/surgery-001> a obo:BFO_0000015 ;
    rdfs:label "surgical procedure" .

<http://example.org/quality/mass-001> a obo:BFO_0000019 ;
    rdfs:label "mass of 75kg" .

<http://example.org/role/patient-001> a obo:BFO_0000023 ;
    rdfs:label "patient role" .


```


### Process Example
#### json
```json
{
  "type": "Process",
  "id": "http://example.org/process/manufacturing-001",
  "label": "Manufacturing Process",
  "definition": "A process of manufacturing a mechanical component",
  "has_participant": [
    {
      "type": "MaterialEntity",
      "id": "http://example.org/object/machine-001",
      "label": "CNC Machine"
    },
    {
      "type": "MaterialEntity",
      "id": "http://example.org/object/operator-001",
      "label": "Machine Operator"
    }
  ],
  "occurs_in": {
    "type": "Site",
    "id": "http://example.org/site/factory-floor-001",
    "label": "Factory Floor Area A"
  },
  "exists_at": {
    "type": "TemporalRegion",
    "id": "http://example.org/time/interval-001",
    "label": "2025-11-19T09:00:00Z to 2025-11-19T11:30:00Z"
  }
}

```

#### jsonld
```jsonld
{
  "@context": "https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/context.jsonld",
  "type": "Process",
  "id": "http://example.org/process/manufacturing-001",
  "label": "Manufacturing Process",
  "definition": "A process of manufacturing a mechanical component",
  "has_participant": [
    {
      "type": "MaterialEntity",
      "id": "http://example.org/object/machine-001",
      "label": "CNC Machine"
    },
    {
      "type": "MaterialEntity",
      "id": "http://example.org/object/operator-001",
      "label": "Machine Operator"
    }
  ],
  "occurs_in": {
    "type": "Site",
    "id": "http://example.org/site/factory-floor-001",
    "label": "Factory Floor Area A"
  },
  "exists_at": {
    "type": "TemporalRegion",
    "id": "http://example.org/time/interval-001",
    "label": "2025-11-19T09:00:00Z to 2025-11-19T11:30:00Z"
  }
}
```

#### ttl
```ttl
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/process/manufacturing-001> a obo:BFO_0000015 ;
    rdfs:label "Manufacturing Process" ;
    obo:BFO_0000057 <http://example.org/object/machine-001>,
        <http://example.org/object/operator-001> ;
    obo:BFO_0000066 <http://example.org/site/factory-floor-001> ;
    obo:BFO_0000108 <http://example.org/time/interval-001> ;
    obo:IAO_0000115 "A process of manufacturing a mechanical component" .

<http://example.org/object/machine-001> a obo:BFO_0000040 ;
    rdfs:label "CNC Machine" .

<http://example.org/object/operator-001> a obo:BFO_0000040 ;
    rdfs:label "Machine Operator" .

<http://example.org/site/factory-floor-001> a obo:BFO_0000029 ;
    rdfs:label "Factory Floor Area A" .

<http://example.org/time/interval-001> a obo:BFO_0000008 ;
    rdfs:label "2025-11-19T09:00:00Z to 2025-11-19T11:30:00Z" .


```

## Schema

```yaml
$schema: https://json-schema.org/draft-07/schema#
description: Basic Formal Ontology (BFO) 2020 schema - ISO/IEC 21838-2:2020
$defs:
  Entity:
    type: object
    properties:
      type:
        type: string
        const: Entity
        x-jsonld-id: '@type'
        x-jsonld-type: '@id'
      id:
        type: string
        format: uri
        x-jsonld-id: '@id'
      label:
        type: string
        description: Human-readable label
        x-jsonld-id: http://www.w3.org/2000/01/rdf-schema#label
    required:
    - type
  Continuant:
    type: object
    properties:
      type:
        type: string
        enum:
        - Continuant
        - IndependentContinuant
        - SpecificallyDependentContinuant
        - GenericallyDependentContinuant
        - MaterialEntity
        - ImmaterialEntity
        - Site
        - Quality
        - RealizableEntity
        - Role
        - Disposition
        - Function
        x-jsonld-id: '@type'
        x-jsonld-type: '@id'
      id:
        type: string
        format: uri
        x-jsonld-id: '@id'
      label:
        type: string
        x-jsonld-id: http://www.w3.org/2000/01/rdf-schema#label
      exists_at:
        type: string
        format: uri
        description: Temporal region at which the continuant exists
        x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000108
        x-jsonld-type: '@id'
    required:
    - type
  MaterialEntity:
    type: object
    properties:
      type:
        type: string
        const: MaterialEntity
        x-jsonld-id: '@type'
        x-jsonld-type: '@id'
      id:
        type: string
        format: uri
        x-jsonld-id: '@id'
      label:
        type: string
        x-jsonld-id: http://www.w3.org/2000/01/rdf-schema#label
      has_quality:
        oneOf:
        - type: object
        - type: array
          items:
            type: object
        description: Quality inhering in this entity
        x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000086
        x-jsonld-type: '@id'
      has_role:
        oneOf:
        - type: object
        - type: array
          items:
            type: object
        description: Role inhering in this entity
        x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000087
        x-jsonld-type: '@id'
      has_disposition:
        oneOf:
        - type: object
        - type: array
          items:
            type: object
        description: Disposition inhering in this entity
        x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000084
        x-jsonld-type: '@id'
      participates_in:
        oneOf:
        - type: object
        - type: array
          items:
            type: object
        description: Process in which this entity participates
        x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000056
        x-jsonld-type: '@id'
      located_in:
        type: string
        format: uri
        description: Spatial region where this entity is located
        x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000171
        x-jsonld-type: '@id'
    required:
    - type
  Occurrent:
    type: object
    properties:
      type:
        type: string
        enum:
        - Occurrent
        - Process
        - ProcessBoundary
        - TemporalRegion
        - SpatiotemporalRegion
        x-jsonld-id: '@type'
        x-jsonld-type: '@id'
      id:
        type: string
        format: uri
        x-jsonld-id: '@id'
      label:
        type: string
        x-jsonld-id: http://www.w3.org/2000/01/rdf-schema#label
    required:
    - type
  Process:
    type: object
    properties:
      type:
        type: string
        const: Process
        x-jsonld-id: '@type'
        x-jsonld-type: '@id'
      id:
        type: string
        format: uri
        x-jsonld-id: '@id'
      label:
        type: string
        x-jsonld-id: http://www.w3.org/2000/01/rdf-schema#label
      has_participant:
        oneOf:
        - type: object
        - type: array
          items:
            type: object
        description: Continuant participating in this process
        x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000057
        x-jsonld-type: '@id'
      realizes:
        oneOf:
        - type: object
        - type: array
          items:
            type: object
        description: Realizable entity realized in this process
        x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000055
        x-jsonld-type: '@id'
      occurs_in:
        type: string
        format: uri
        description: Material or immaterial entity in which this process occurs
        x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000066
        x-jsonld-type: '@id'
      exists_at:
        type: string
        format: uri
        description: Temporal region at which this process exists
        x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000108
        x-jsonld-type: '@id'
    required:
    - type
  Quality:
    type: object
    properties:
      type:
        type: string
        const: Quality
        x-jsonld-id: '@type'
        x-jsonld-type: '@id'
      id:
        type: string
        format: uri
        x-jsonld-id: '@id'
      label:
        type: string
        x-jsonld-id: http://www.w3.org/2000/01/rdf-schema#label
      quality_of:
        type: string
        format: uri
        description: Entity in which this quality inheres
        x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000080
        x-jsonld-type: '@id'
    required:
    - type
  Role:
    type: object
    properties:
      type:
        type: string
        const: Role
        x-jsonld-id: '@type'
        x-jsonld-type: '@id'
      id:
        type: string
        format: uri
        x-jsonld-id: '@id'
      label:
        type: string
        x-jsonld-id: http://www.w3.org/2000/01/rdf-schema#label
      role_of:
        type: string
        format: uri
        description: Entity that bears this role
        x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000081
        x-jsonld-type: '@id'
      realized_in:
        type: string
        format: uri
        description: Process in which this role is realized
        x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000054
        x-jsonld-type: '@id'
    required:
    - type
anyOf:
- $ref: '#/$defs/Entity'
- $ref: '#/$defs/Continuant'
- $ref: '#/$defs/MaterialEntity'
- $ref: '#/$defs/Occurrent'
- $ref: '#/$defs/Process'
- $ref: '#/$defs/Quality'
- $ref: '#/$defs/Role'
x-jsonld-prefixes:
  bfo: http://purl.obolibrary.org/obo/BFO_
  rdfs: http://www.w3.org/2000/01/rdf-schema#
  obo: http://purl.obolibrary.org/obo/
  skos: http://www.w3.org/2004/02/skos/core#
  owl: http://www.w3.org/2002/07/owl#
  dc: http://purl.org/dc/elements/1.1/
  dct: http://purl.org/dc/terms/
  oboInOwl: http://www.geneontology.org/formats/oboInOwl#
x-jsonld-extra-terms:
  Entity: http://purl.obolibrary.org/obo/BFO_0000001
  Continuant: http://purl.obolibrary.org/obo/BFO_0000002
  Occurrent: http://purl.obolibrary.org/obo/BFO_0000003
  IndependentContinuant: http://purl.obolibrary.org/obo/BFO_0000004
  SpecificallyDependentContinuant: http://purl.obolibrary.org/obo/BFO_0000020
  GenericallyDependentContinuant: http://purl.obolibrary.org/obo/BFO_0000031
  MaterialEntity: http://purl.obolibrary.org/obo/BFO_0000040
  ImmaterialEntity: http://purl.obolibrary.org/obo/BFO_0000141
  Site: http://purl.obolibrary.org/obo/BFO_0000029
  SpatialRegion: http://purl.obolibrary.org/obo/BFO_0000006
  Quality: http://purl.obolibrary.org/obo/BFO_0000019
  RealizableEntity: http://purl.obolibrary.org/obo/BFO_0000017
  Role: http://purl.obolibrary.org/obo/BFO_0000023
  Disposition: http://purl.obolibrary.org/obo/BFO_0000016
  Function: http://purl.obolibrary.org/obo/BFO_0000034
  Process: http://purl.obolibrary.org/obo/BFO_0000015
  ProcessBoundary: http://purl.obolibrary.org/obo/BFO_0000035
  TemporalRegion: http://purl.obolibrary.org/obo/BFO_0000008
  SpatiotemporalRegion: http://purl.obolibrary.org/obo/BFO_0000011
  ZeroDimensionalTemporalRegion: http://purl.obolibrary.org/obo/BFO_0000148
  OneDimensionalTemporalRegion: http://purl.obolibrary.org/obo/BFO_0000038
  ZeroDimensionalSpatialRegion: http://purl.obolibrary.org/obo/BFO_0000018
  OneDimensionalSpatialRegion: http://purl.obolibrary.org/obo/BFO_0000026
  TwoDimensionalSpatialRegion: http://purl.obolibrary.org/obo/BFO_0000009
  ThreeDimensionalSpatialRegion: http://purl.obolibrary.org/obo/BFO_0000028
  Object: http://purl.obolibrary.org/obo/BFO_0000030
  ObjectAggregate: http://purl.obolibrary.org/obo/BFO_0000027
  FiatObjectPart: http://purl.obolibrary.org/obo/BFO_0000024
  definition: http://purl.obolibrary.org/obo/IAO_0000115
  elucidation: http://purl.obolibrary.org/obo/IAO_0000600
  example: http://purl.obolibrary.org/obo/IAO_0000112
  editor_note: http://purl.obolibrary.org/obo/IAO_0000116
  alternative_term: http://purl.obolibrary.org/obo/IAO_0000118
  has_part:
    x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000051
    x-jsonld-type: '@id'
  part_of:
    x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000050
    x-jsonld-type: '@id'
  has_function:
    x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000085
    x-jsonld-type: '@id'
  function_of:
    x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000079
    x-jsonld-type: '@id'
  disposition_of:
    x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000082
    x-jsonld-type: '@id'
  location_of:
    x-jsonld-id: http://purl.obolibrary.org/obo/BFO_0000124
    x-jsonld-type: '@id'

```

Links to the schema:

* YAML version: [schema.yaml](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/schema.json)
* JSON version: [schema.json](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/schema.yaml)


# JSON-LD Context

```jsonld
{
  "@context": {
    "type": {
      "@id": "@type",
      "@type": "@id"
    },
    "id": "@id",
    "label": "rdfs:label",
    "exists_at": {
      "@id": "bfo:0000108",
      "@type": "@id"
    },
    "has_quality": {
      "@id": "bfo:0000086",
      "@type": "@id"
    },
    "has_role": {
      "@id": "bfo:0000087",
      "@type": "@id"
    },
    "has_disposition": {
      "@id": "bfo:0000084",
      "@type": "@id"
    },
    "participates_in": {
      "@id": "bfo:0000056",
      "@type": "@id"
    },
    "located_in": {
      "@id": "bfo:0000171",
      "@type": "@id"
    },
    "has_participant": {
      "@id": "bfo:0000057",
      "@type": "@id"
    },
    "realizes": {
      "@id": "bfo:0000055",
      "@type": "@id"
    },
    "occurs_in": {
      "@id": "bfo:0000066",
      "@type": "@id"
    },
    "quality_of": {
      "@id": "bfo:0000080",
      "@type": "@id"
    },
    "role_of": {
      "@id": "bfo:0000081",
      "@type": "@id"
    },
    "realized_in": {
      "@id": "bfo:0000054",
      "@type": "@id"
    },
    "Entity": "bfo:0000001",
    "Continuant": "bfo:0000002",
    "Occurrent": "bfo:0000003",
    "IndependentContinuant": "bfo:0000004",
    "SpecificallyDependentContinuant": "bfo:0000020",
    "GenericallyDependentContinuant": "bfo:0000031",
    "MaterialEntity": "bfo:0000040",
    "ImmaterialEntity": "bfo:0000141",
    "Site": "bfo:0000029",
    "SpatialRegion": "bfo:0000006",
    "Quality": "bfo:0000019",
    "RealizableEntity": "bfo:0000017",
    "Role": "bfo:0000023",
    "Disposition": "bfo:0000016",
    "Function": "bfo:0000034",
    "Process": "bfo:0000015",
    "ProcessBoundary": "bfo:0000035",
    "TemporalRegion": "bfo:0000008",
    "SpatiotemporalRegion": "bfo:0000011",
    "ZeroDimensionalTemporalRegion": "bfo:0000148",
    "OneDimensionalTemporalRegion": "bfo:0000038",
    "ZeroDimensionalSpatialRegion": "bfo:0000018",
    "OneDimensionalSpatialRegion": "bfo:0000026",
    "TwoDimensionalSpatialRegion": "bfo:0000009",
    "ThreeDimensionalSpatialRegion": "bfo:0000028",
    "Object": "bfo:0000030",
    "ObjectAggregate": "bfo:0000027",
    "FiatObjectPart": "bfo:0000024",
    "definition": "obo:IAO_0000115",
    "elucidation": "obo:IAO_0000600",
    "example": "obo:IAO_0000112",
    "editor_note": "obo:IAO_0000116",
    "alternative_term": "obo:IAO_0000118",
    "has_part": {
      "@id": "bfo:0000051",
      "@type": "@id"
    },
    "part_of": {
      "@id": "bfo:0000050",
      "@type": "@id"
    },
    "has_function": {
      "@id": "bfo:0000085",
      "@type": "@id"
    },
    "function_of": {
      "@id": "bfo:0000079",
      "@type": "@id"
    },
    "disposition_of": {
      "@id": "bfo:0000082",
      "@type": "@id"
    },
    "location_of": {
      "@id": "bfo:0000124",
      "@type": "@id"
    },
    "bfo": "obo:BFO_",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "obo": "http://purl.obolibrary.org/obo/",
    "skos": "http://www.w3.org/2004/02/skos/core#",
    "owl": "http://www.w3.org/2002/07/owl#",
    "dc": "http://purl.org/dc/elements/1.1/",
    "dct": "http://purl.org/dc/terms/",
    "oboInOwl": "http://www.geneontology.org/formats/oboInOwl#",
    "@version": 1.1
  }
}
```

You can find the full JSON-LD context here:
[context.jsonld](https://raw.githubusercontent.com/GeoLabs/bblocks-bfo/undefined/build/annotated/bbr/bfo/core/context.jsonld)

## Sources

* [BFO 2020 GitHub Repository](https://github.com/BFO-ontology/BFO-2020)
* [ISO/IEC 21838-2:2020 - Information technology — Top-level ontologies (TLO) — Part 2: Basic Formal Ontology (BFO)](https://www.iso.org/standard/74572.html)
* [Building Ontologies with Basic Formal Ontology](https://mitpress.mit.edu/9780262527811/building-ontologies-with-basic-formal-ontology/)
* [BFO Documentation](https://basic-formal-ontology.org/bfo-2020.html)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/GeoLabs/bblocks-bfo](https://github.com/GeoLabs/bblocks-bfo)
* Path: `_sources/core`

