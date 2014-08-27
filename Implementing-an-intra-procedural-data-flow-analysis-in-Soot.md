### What is an intra-procedural data-flow analysis anyway?

The [Wikipedia page](http://en.wikipedia.org/wiki/Dataflow_analysis) describes it quite alright: an intra-procedural data-flow analysis operates on a control-flow graph – called [UnitGraph](http://www.sable.mcgill.ca/soot/doc/soot/toolkits/graph/UnitGraph.html) in Soot – for a single method. A unit graph contains statements as nodes, and there is an edge between two nodes if control can flow from the statement represented by the source node to the statement represented by the target node.

A data-flow analysis associates two elements with each node in the unit graph, usually two so-called flow sets: one in-set and one out-set. These sets are (1) initialized, then (2) propagated through the unit graph along statement nodes until (3) a fixed point is reached.

In the end, all you do is inspect the flow set before and after each statement. By the design of the analysis, your flow sets should tell you exactly the information you need.

### Forward, backward or branched?

There exist three different kind of [FlowAnalysis](http://www.sable.mcgill.ca/soot/doc/soot/toolkits/scalar/FlowAnalysis.html) implementations in Soot:

* [ForwardFlowAnalysis](http://www.sable.mcgill.ca/soot/doc/soot/toolkits/scalar/BackwardFlowAnalysis.html) – this analysis starts at the entry statement of a UnitGraph and propagates forward from there,
* [BackwardsFlowAnalysis](http://www.sable.mcgill.ca/soot/doc/soot/toolkits/scalar/BackwardFlowAnalysis.html) – this analysis starts at the exit node(s) of a Unit Graph and propagates back from there (as an alternative you can produce the [InverseGraph](http://www.sable.mcgill.ca/soot/doc/soot/toolkits/graph/InverseGraph.html( of your UnitGraph and use a ForwardFlowAnalysis; it does not matter); and
* [ForwardBranchedFlowAnalysis](http://www.sable.mcgill.ca/soot/doc/soot/toolkits/scalar/ForwardBranchedFlowAnalysis.html) – this is essentially a forward analysis but it allows you to propagate different flow sets into different branches. For instance, if you process a statement like `if(p!=null)` then you may propagate the into “p is not null” into the “then” branch and “p is null” into the ”else” branch.

What direction you want to use depends entirely on your analysis problem. In the following we assume that we want to do a forward analysis.