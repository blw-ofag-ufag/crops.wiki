``` mermaid
classDiagram

    class `cube:Observation`
    class `cube:ObservationSet`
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

    `cube:Cube` --> `cube:ObservationSet`: cube#58;observationSet
    `cube:ObservationSet` --> `cube:Observation`: cube#58;observation

```