In order to describe the attributes of diverse 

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