Meld is a project for exploring what is necessary meet DUNE's framework needs.

## Motivation

Existing data-processing frameworks for HEP experiments are largely based on
collider-physics concepts, which may be based on rigid, event-based data hierarchies.
These data organizations are not always helpful for neutrino experiments, which must
sometimes work around such restrictions by manually splitting apart events into constructs
that are better suited for neutrino physics.

The purpose of Meld is to explore more flexible data organizations by treating a
frameworks job as:

1. A graph of data-product sequences connected by...
2. User-defined functions that serve as operations to...
3. Framework-provided higher-order functions.

Each of these aspects is discussed below:

- [Data-centric graph processing](https://github.com/knoepfel/meld/wiki/Data-centric-graph-processing)
- [Higher-order functions](https://github.com/knoepfel/meld/wiki/Higher-order-functions)

## Data-centric graph processing

## Higher-order functions

| Higher-order function   | Product sequence mapping | User operation        |
| ----------------------- | ------------------------ | --------------------- |
| **Transform** (map)     | $`(\boldsymbol{a})_n \xrightarrow{f} (\boldsymbol{b})_n`$ | $`f(\boldsymbol{a}) \rightarrow \boldsymbol{b}`$ |
| **Filter**              | $`(\boldsymbol{a})_n \xrightarrow{f} (\boldsymbol{a})_m`$ | $`f(\boldsymbol{a}) \rightarrow \text{Bool}`$ |
| **Monitor**             | $`(\boldsymbol{a})_n \xrightarrow{f} (\ \ )_0`$ | $`f(\boldsymbol{a}) \rightarrow \text{Void}`$ |
| **Reduction** (fold)    | $`(\boldsymbol{a})_n \xrightarrow{f} (\boldsymbol{b})_1`$ | $`f(\boldsymbol{a}, \boldsymbol{b}) \rightarrow \boldsymbol{b}`$ |
| **Splitter** (unfold)   | $`(\boldsymbol{a})_1 \xrightarrow{f} (\boldsymbol{b})_n`$ | $`f(\boldsymbol{a}) \rightarrow (\boldsymbol{b})_p`$ |

## User-defined operations