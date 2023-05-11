Graph-based processing can be a very efficient and intuitive way to schedule tasks that must be executed given a set of constraints or dependencies.  For example in the following graph (taken from [here](https://en.wikipedia.org/wiki/Directed_acyclic_graph)), the nodes represent tasks to be executed, and the edges (or arrows) indicate the flow of data required by each node to fulfill its preconditions for execution.

<img src="https://upload.wikimedia.org/wikipedia/commons/f/fe/Tred-G.svg" width=25%>

Although this view of graphs is very common, it does not represent the organization of data that are passed along the edges connecting the nodes.  With Meld, we will "invert" the view and consider the *data* as nodes, and the tasks as edges that connect the data via mathematical mappings.

<img src="https://github.com/knoepfel/meld/assets/7603566/b0c93b3c-8308-4529-90dd-bac0dc193845" width=25%>

The types of operations included in the above image are higher-order functions, described [here](https://github.com/knoepfel/meld/wiki/Higher-order-functions).
