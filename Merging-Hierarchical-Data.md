# Introduction

When merging two databases (DB<sub>A</sub> and DB<sub>B</sub>), we often assume the challenge is syntactic (formatting dates, cleaning strings). However, the true challenge is often **semantic alignment**. When both databases describe concepts using different hierarchies (taxonomies), simple "find and replace" strategies fail.

In agricultural and biological data, concepts are rarely isolated. They exist in a polyhierarchy, i.e. a directed acyclic graph, where a concept like "Spring Wheat" has multiple parents ("Wheat" and "Spring Crops").

This guide outlines the set theory logic and the practical construction of a multidimensional mapping table required to merge such data safely.

## A toy polyhierarchy

To understand the complexity of merging these structures, it is helpful to look at a simplified problem. Real-world data is messy; the following model isolates the specific edge cases that cause data loss or double-counting errors.

```mermaid
graph TD
    classDef dbA fill:#f4cccc;
    classDef dbB fill:#dae8fc;
    classDef both fill:#e1d5e7;

    Cereals(Cereals):::dbA
    Fodder(Fodder Crops):::dbB
    SpringCrops(Spring Crops):::dbB
    Wheat(Wheat):::both
    Rye(Rye):::dbB
    Maize(Maize):::both
    SpringWheat(Spring Wheat):::dbB
    RedSpring(Red Spring Wheat):::dbA
    Rice(Rice):::dbA
    Oats(Oats):::dbB

    Cereals --> Wheat
    Cereals --> Rye
    Cereals --> Maize
    Cereals --> Rice
    Cereals --> Oats
    Fodder --> Maize
    SpringCrops --> SpringWheat
    Wheat --> SpringWheat
    SpringWheat --> RedSpring

    subgraph Legend
        direction TB
        L1(Concept in DB A only):::dbA
        L2(Concept in DB B only):::dbB
        L3(Concept in both DB A and DB B):::both
    end
    style Legend fill:none,stroke:#888,stroke-width:1px,stroke-dasharray: 5 5
    RedSpring ~~~ Legend
    Oats ~~~ Legend
```

In the diagram above, we visualize concepts in two databases:

1. Database A (DB<sub>A</sub>, red): A source heavily focused on biological taxonomy.
2. Database B (DB<sub>B</sub>, blue): A target focused on usage and seasonality.

The usage of a concept in both databases is colored purple.
Notice specifically the polyhierarchy where a single crop interacts with parents from both databases.

# The Theoretical Framework

To map two databases, we must move beyond string matching and look at the extension of the concepts. The *extension* is the set of all real-world objects that fall under a concept definition.

Let $S$ be a concept in your Source Database (DB<sub>A</sub>).
Let $T$ be a concept in your Target Database (DB<sub>B</sub>).

We are evaluating the set-theoretical relationship between the data points contained in $S$ and $T$.

## Identity

This is the anchor point of any merge—where the semantic definition is identical in both systems.

  * **Logic:** $S = T$ (The sets are equivalent).
  * **Example:** $S=$ "Wheat", $T=$ "Wheat". The purple coloring implies concept identity.
  * **Implication:** Both databases define the crop exactly the same way.
  * **Action:** Direct translation (`skos:exactMatch`). Copy values directly.

## Subsumption

This is the most desirable relationship for data merging, often called a "Roll-Up".

  * **Logic:** $S \subset T$ (The Source is a proper subset of the Target).
  * **Example:** $S=$ "Red Spring Wheat" (DB\<sub\>A\</sub\>), $T=$ "Spring Wheat" (DB\<sub\>B\</sub\>).
  * **Implication:** Every instance of Red Spring Wheat is necessarily Spring Wheat, but not vice versa.
  * **Action:** **Aggregation** (`skos:broadMatch`). You can safely **SUM** $S$ into $T$. You lose granularity (specificity), but you maintain data accuracy.

## Super-ordination

This is the most dangerous relationship, often called "The Ambiguity".

  * **Logic:** $T \subset S$ (The Target is a subset of the Source).
  * **Example:** $S=$ "Cereals" (DB\<sub\>A\</sub\>), $T=$ "Rye" (DB\<sub\>B\</sub\>).
  * **Implication:** The Source ($S$) contains Rye, but it also contains Oats, Rice, and Barley. You cannot map $S \to T$ without inventing false data.
  * **Action:** **Probabilistic Disaggregation** (`skos:narrowMatch`). You must split the value of $S$ across multiple targets ($T_1, T_2...$) based on a heuristic weight (e.g., "Rye represents 15% of Cereals in this region").

## Disjointness

This occurs when concepts share a distant ancestor but are mutually exclusive.

  * **Logic:** $S \cap T = \emptyset$ (The intersection is empty).
  * **Example:** $S=$ "Rice" (DB\<sub\>A\</sub\>), $T=$ "Oats" (DB\<sub\>B\</sub\>).
  * **Implication:** Even though both are Cereals, no Rice is Oats.
  * **Action:** **Exclusion**. You cannot map $S$ to $T$. $S$ must be mapped to a generic "Other" bucket or dropped from the merge entirely.

## Polyhierarchy

This occurs when a concept belongs to multiple hierarchies simultaneously (The "Diamond").

  * **Logic:** $S \subset T_1$ AND $S \subset T_2$.
  * **Example:** $S=$ "Spring Wheat".
      * $T_1=$ "Wheat" (Biological Taxonomy).
      * $T_2=$ "Spring Crops" (Seasonality).
  * **Action:** **Faceted Mapping**. You cannot use a simple lookup. You must introduce an **Axis** (Context) column.
      * If you sum $S$ into *both* $T_1$ and $T_2$, you create accurate subtotals for specific reports.
      * *Warning:* You cannot calculate `SUM(Wheat) + SUM(Spring Crops)` because $S$ would be **double-counted**.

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