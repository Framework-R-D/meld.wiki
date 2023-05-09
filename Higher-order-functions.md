The Wikipedia definition of a [higher-order function](https://en.wikipedia.org/wiki/Higher-order_function) is:

> A function that does at least one of the following:
>
> - takes one or more functions as arguments, which is a parameter of a procedure that is itself a procedure,
> - returns a function as its result.

The first item above applies for framework contexts.  In particular, the framework user supplies a function $f$ that serves as an *operation* to a framework-supported higher-order function of the form:

<ul>
  $\left\{(\boldsymbol{a})_n \xrightarrow{f} (\boldsymbol{b})_m\right\} \in \mathcal{D}$
</ul>

where $\mathcal{D}$ is the *domain* of the higher-order function.

## Function domains

## Supported higher-order functions

Meld's supported higher-order functions are shown in the table below.

| Higher-order function   | Product sequence mapping | User operation        |
| ----------------------- | ------------------------ | --------------------- |
| **Transform** (map)     | $(\boldsymbol{a})_n \xrightarrow{f} (\boldsymbol{b})_n$ | $f(\boldsymbol{a}) \rightarrow \boldsymbol{b}$ |
| **Filter**              | $(\boldsymbol{a})_n \xrightarrow{f} (\boldsymbol{a})_m$ | $f(\boldsymbol{a}) \rightarrow \text{Bool}$ |
| **Monitor**             | $(\boldsymbol{a})_n \xrightarrow{f} (\ \ )_0$ | $f(\boldsymbol{a}) \rightarrow \text{Void}$ |
| **Reduction** (fold)    | $(\boldsymbol{a})_n \xrightarrow{f} (\boldsymbol{b})_1$ | $f_\boldsymbol{b}(\boldsymbol{a}) \rightarrow \boldsymbol{b}$ |
| **Splitter** (unfold)   | $`(\boldsymbol{a})_1 \xrightarrow{f} (\boldsymbol{b})_n`$ | $`f_p(\boldsymbol{a}) \rightarrow (\boldsymbol{b})_p`$ |