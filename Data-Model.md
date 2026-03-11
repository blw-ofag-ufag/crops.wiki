The core of the data model is the `:Cultivation`.
It is categorized by it's own subclasses, though all subclasses themselves are declared `:CultivationType`.

``` mermaid
classDiagram
    class `:CultivationType` {
        schema:name
        schema:description
    }
    class `:Cultivation` {
        schema:startDate
        schema:endDate
    }
    `:CultivationType` ..|> `owl:Class`: rdfs#58;subClassOf
    `:CultivationType` --> `:CultivationType`: rdfs#58;subClassOf
    `:Cultivation` --> `:CultivationType`: rdf#58;type
    `:Cultivation` --> `:Area`: #58;area
```

The instances of `:CultivationType` (i.e. the subclasses of `:Cultivation`) are what makes up the crop polyhierarchy.
Since the usage of classes of the polyhierarchy in different systems need to be referenced themselves (e.g., they have an own name, or start- and end-dates regarding validity or any other attributes), we need to create separate nodes for the *usage of a subclass in any given system*.

To model this, we use the cube.link ontology. Not only is it quite fitting in this case, it also allows us to visualize these datasets as interactive graphs, tables etc.

``` mermaid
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
