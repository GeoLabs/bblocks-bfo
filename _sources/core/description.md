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
