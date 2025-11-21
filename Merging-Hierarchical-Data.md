# Introduction

When merging two databases (DB<sub>A</sub> and DB<sub>B</sub>), we often assume the challenge is syntactic (formatting dates, cleaning strings). However, the true challenge is often **semantic alignment**. When both databases describe concepts using different hierarchies (taxonomies), simple "find and replace" strategies fail.

In agricultural and biological data, concepts are rarely isolated. They exist in a polyhierarchy, i.e. a directed acyclic graph, where a concept like "Spring Wheat" has multiple parents ("Wheat" and "Spring Crops").

This guide outlines the set theory logic and the practical construction of a multidimensional mapping table required to merge such data safely.

## A toy polyhierarchy

To understand the complexity of merging these structures, it is helpful to look at a simplified problem. Real-world data is messy; the following model isolates the specific edge cases that cause data loss or double-counting errors.

```mermaid
graph TD
    classDef dbA fill:#f4cccc,stroke:#888;
    classDef dbB fill:#dae8fc,stroke:#888;
    classDef both fill:#e1d5e7,stroke:#888;
    classDef none fill:#00000000,stroke:#888;

    Cereals(Cereals):::dbA
    SpringCrops(Spring Crops):::dbB
    Wheat(Wheat):::both
    Rye(Rye):::dbB
    Maize(Maize):::dbB
    SilageMaize(Silage maize):::dbA
    Sweetcorn(Sweetcorn):::dbA
    SpringWheat(Spring Wheat):::dbA
    Rice(Rice):::dbA
    Crops(Crops):::none
    AutumnWheat(Autumn wheat):::none

    Crops --> SpringCrops
    Crops --> Cereals
    Cereals --> Wheat
    Cereals --> Rye
    Cereals --> Maize
    Maize --> SilageMaize
    Maize --> Sweetcorn
    Cereals --> Rice
    SpringCrops --> SpringWheat
    Wheat --> SpringWheat
    Wheat --> AutumnWheat

    subgraph Legend
        direction TB
        L0(Unused<br>concept):::none
        L1(Concept<br>in A):::dbA
        L2(Concept<br>in B):::dbB
        L3(Concept in<br>A and B):::both
    end

    style Legend fill:none,stroke:#888,stroke-width:1px,stroke-dasharray: 5 5
    SpringWheat ~~~ Legend
    Sweetcorn ~~~ Legend
```

In the diagram above, we visualise concepts in two databases:

1. Database A (DB<sub>A</sub>, red): A source heavily focused on biological taxonomy.
2. Database B (DB<sub>B</sub>, blue): A target focused on usage and seasonality.

So, our goal is to create a mapping from the concepts in DB<sub>A</sub> to the ones in DB<sub>B</sub>.

> [!NOTE]
> With hierarchic data such as the one in above's example, a mapping of concepts from DB<sub>A</sub> to DB<sub>B</sub> isn't necessarily the same as a mapping of concepts from DB<sub>B</sub> to DB<sub>A</sub>.

The usage of a concept in both databases is colored purple.
Notice specifically the polyhierarchy where a single crop interacts with parents from both databases.

# Theoretical Framework

To map two databases, we must move beyond string matching and look at the extension of the concepts. The *extension* is the set of all real-world objects that fall under a concept definition.

Let $S$ be a concept in your Source Database (DB<sub>A</sub>).
Let $T$ be a concept in your Target Database (DB<sub>B</sub>).

We are evaluating the set-theoretical relationship between the data points contained in $S$ and $T$.

## Identity

This is the anchor point of any merge—where the semantic definition is identical in both systems.
The sets are equivalent.

$$
S = T
$$

In our toy example, this is the case for $S = T=$ "Wheat", which is also implied by the purple coloring.
Since both databases define the crop exactly the same way, we can make a direct translation (`skos:exactMatch`).
Practically, this means we copy the values directly from DB<sub>A</sub> to DB<sub>B</sub>.

## Subsumption

This is also a desirable relationship for data merging, often called a "Roll-Up".
The source is a proper subset of the target.

$$
S \subset T
$$

For example, $S=$ "Red Spring Wheat" (DB<sub>A</sub>), $T=$ "Spring Wheat" (DB<sub>B</sub>).
This means that every instance of red spring wheat is necessarily spring wheat, but not vice versa.
We can safely aggregate (`skos:broadMatch`) $S$ into $T$.
Doing this, we lose granularity (specificity), but maintain data accuracy.

## Super-ordination

This is the most dangerous relationship. The target is a subset of the source:

$$
T \subset S
$$

For example, $S=$ "Cereals" (DB<sub>A</sub>), $T=$ "Rye" (DB<sub>B</sub>). The Source ($S$) contains Rye, but it also contains Oats, Rice, and Barley. We cannot map $S \to T$ without inventing false data. Hence, we need **probabilistic disaggregation** (`skos:narrowMatch`). We must split the value of $S$ across multiple targets ($T_1, T_2...$) based on a heuristic weight (e.g., "Rye represents 15% of Cereals in this region").

## Disjointness

This occurs when concepts share a distant ancestor but are mutually exclusive.
The intersection is empty

$$
S \cap T = \emptyset
$$

For example, $S=$ "Rice" (DB<sub>A</sub>) and $T=$ "Oats" (DB<sub>B</sub>) are completely disjoint, meaning that if an element is in $S$, it is guaranteed to *not be* in $T$.
Even though both are cereals, no rice is oats.

## Polyhierarchy

This occurs when a concept belongs to multiple hierarchies simultaneously.

$$S \subset (T_1 \cap T_2)$$

In our example, $S=$ "Spring Wheat", $T_1=$ "Wheat" (Biological Taxonomy), and $T_2=$ "Spring Crops" (Seasonality).
To deal with this, we need **faceted mapping**.
We cannot use a simple lookup. We must introduce an **Axis** (Context) column.
If we were to sum $S$ into *both* $T_1$ and $T_2$, we create accurate subtotals for specific reports.
We cannot calculate `SUM(Wheat) + SUM(Spring Crops)` because $S$ would be **double-counted**.

# The Practical Implementation (The Mapping Table)

We do not use custom terminology for these relations. We use **SKOS (Simple Knowledge Organization System)**, the W3C standard for thesauri.

To handle the complexities of DAGs and Polyhierarchy, the mapping table must be **Multidimensional**. It requires an "Axis" column to differentiate *which* parent we are mapping to.

## The Scenario

- **DB<sub>A</sub> (Source):** Highly granular. Contains specific varieties like "Red Spring Wheat" and general terms like "Cereals".
- **DB<sub>B</sub> (Target):** Contains "Wheat", "Barley", and a seasonal category "Spring Crops".

## The Master Mapping Table

| Source ID (DB<sub>A</sub>) | SKOS Relation | Target ID (DB<sub>B</sub>) | Axis / Facet | Weight ($w$) | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Red Spring Wheat** | `skos:broadMatch` | `Wheat` | **Taxonomy** | 1.0 | Safe Roll-up ($S \subset T$). |
| **Red Spring Wheat** | `skos:broadMatch` | `Spring Crops` | **Seasonality** | 1.0 | **Polyhierarchy.** $S$ is also a Spring Crop. |
| **Durum Wheat** | `skos:broadMatch` | `Wheat` | **Taxonomy** | 1.0 | Safe Roll-up. |
| **Winter Wheat** | `skos:broadMatch` | `Wheat` | **Taxonomy** | 1.0 | Safe Roll-up. |
| **Cereals** | `skos:narrowMatch` | `Wheat` | **Taxonomy** | **0.6** | **1:N Split.** Heuristic: 60% of general "Cereals" is Wheat. |
| **Cereals** | `skos:narrowMatch` | `Barley` | **Taxonomy** | **0.4** | **1:N Split.** Heuristic: 40% is Barley. |
| **Maize** | `skos:relatedMatch` | `Fodder` | **Use** | 1.0 | **Overlap.** Only maps if analyzing usage, not biology. |

## How to Read This Table

1.  **The Relations:**
    * `broadMatch`: The Source is *narrower* than the Target. We roll up.
    * `narrowMatch`: The Source is *broader* than the Target. We must split (using the `Weight` column).
    * `exactMatch`: (Not shown) Direct 1:1 translation.

2.  **The Axis (Handling Polyhierarchy):**
    * Notice "Red Spring Wheat" appears **twice**.
    * If you are generating a report on **Biology**, you filter the mapping table: `WHERE Axis = 'Taxonomy'`. The "Spring Crops" row is ignored.
    * If you are generating a report on **Farming Seasons**, you filter: `WHERE Axis = 'Seasonality'`. The "Wheat" row is ignored.
    * *Crucial:* This prevents the "Double Counting" error where Red Spring Wheat adds to the total twice.

3.  **The Weights (Handling Ambiguity):**
    * The "Cereals" row maps to both Wheat and Barley. The weights ($0.6 + 0.4 = 1.0$) ensure that when we distribute the generic "Cereals" data, we preserve the total volume.

# Execution Strategy

When performing the actual merge (via SQL, Python, or R), follow this workflow:

## Step 1: Define Directionality

Mapping is a **Directed Graph**. Do not assume the table is reversible.
- If merging A $\to$ B, you look up A in the "Source" column.
- If merging B $\to$ A, you need a separate (or inverted) table, because a `broadMatch` becomes a `narrowMatch` when reversed. *A Roll-up becomes a Split.*

## Step 2: Pre-Processing (The Pivot)
Before merging, decide on your **Aggregation Axis**. You cannot merge "everything at once" in a polyhierarchical system.
- *Decision:* "We are merging DB<sub>A</sub> into DB<sub>B</sub> to update the **Taxonomy** tables."
- *Filter:* Keep only rows where `Axis == 'Taxonomy'`.

## Step 3: The Merge Logic

Iterate through your Source Data:
1.  **Match:** Find Source Term in the Mapping Table.
2.  **Check Predicate:**
    * If `exactMatch`: Copy value to Target.
    * If `broadMatch`: Add value to Target bucket (Summation).
    * If `narrowMatch`: Multiply value by `Weight`, then add to Target buckets.
3.  **Result:** A dataset transformed into the Target's ontology.