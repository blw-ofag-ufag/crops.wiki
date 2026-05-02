# Core

The foundation of the data model relies on the `:Cultivation` class. It is systematically categorized through its own subclass hierarchy; notably, to facilitate metamodeling, all such subclasses are instantiated as `:CultivationType`.

```mermaid
classDiagram
    class `:CultivationType` {
        schema:name
        schema:description
    }
    class `:Cultivation` {
        schema:startDate
        schema:endDate
    }
    `:CultivationType` ..|> `owl:Class`: rdf#58;type
    `:CultivationType` --> `:CultivationType`: rdfs#58;subClassOf
    `:CultivationType` --> `:Cultivation`: rdfs#58;subClassOf
    `:Cultivation` --> `:Area`: #58;area
```

The instances of `:CultivationType`, which are subclasses of `:Cultivation`, constitute the crop polyhierarchy.
In order to model this class-polyhierarchy, we use the [RDF Schema 1.1](https://www.w3.org/TR/rdf11-schema/) as well as [OWL 2 Web Ontology Language
RDF-Based Semantics](https://www.w3.org/TR/owl2-rdf-based-semantics/).
Because the application of these hierarchical classes across distinct external systems requires independent referencing (for example, to assign system-specific names or assert temporal validity), it is necessary to reify the *usage of a subclass within a given system* into discrete RDF nodes.

# Usage of a subclass within a given system

To model this reification, we employ the [Cube Schema (cube.link)](https://cube.link/). This schema is not only appropriate for representation of tabular data but also provides native compatibility with [visualize.admin.ch](https://visualize.admin.ch), a platform for interactive dataset visualization.

The `cube.link` ontology is a generic, domain-independent RDF vocabulary designed to map and model multidimensional data on the Semantic Web. Developed within the context of the Swiss federal administration, it provides a flexible framework for publishing "tidy data" structures analogous to OLAP cubes. 

```mermaid
classDiagram

    class `cube:Cube` {
        schema:name
        schema:description
        schema:creativeWorkStatus
        schema:dateCreated
        schema:datePublished
        dcterms:creator
        dcterms:accrualPeriodicity
    }
    class `cube:Constraint`
    class `cube:ObservationSet`
    class `cube:Observation` {
        schema:identifier
        schema:name
        schema:validFrom
        schema:validTo
    }
    class `:CultivationType` {
        schema:name
    }

    `cube:Cube` --> `cube:ObservationSet`: cube#58;observationSet
    `cube:Cube` --> `cube:Constraint`: cube#58;observationConstraint
    `cube:ObservationSet` --> `cube:Observation`: cube#58;observation
    `cube:Observation` --> `:CultivationType`: #58;cultivationType
    `cube:Observation` --> `:CultivationType`: #58;cultivationGroup
    `cube:Observation` --> `:CultivationType`: #58;cultivationCategory

```

The class diagram above illustrates the integration of the internal `:CultivationType` polyhierarchy into the multidimensional `cube.link` framework.

The `cube:Cube` class serves as the principal entry point for the dataset, encapsulating high-level provenance and bibliographical metadata (such as `schema:datePublished` and `dcterms:creator`). Structurally, the `cube:Cube` aggregates data points via the `cube:observationSet` property and defines integrity rules and property metadata through the `cube:observationConstraint` property.
