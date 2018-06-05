Joyce 6/4/18

## `vizNetwork`

[`vizNetwork`](https://datastorm-open.github.io/visNetwork/) -- R implementation of [vis.js](http://visjs.org/showcase/index.html) JavaScript library for drawing interactive network visualizations (called by `drake` and `DependenciesGraph`)

`vizNetwork` resources
[Intro vignette](https://cran.r-project.org/web/packages/visNetwork/vignettes/Introduction-to-visNetwork.html)

[`vis.js` documentation](http://visjs.org/) -- not identical to R implementation, but provides more detailed explanations of key functions and parameters.  

[`vis.js` examples](http://visjs.org/network_examples.html) -- lots of examples, the [physics configuration](http://visjs.org/examples/network/physics/physicsConfiguration.html) interface is particularly useful for testing out different layout options

[`vizNetwork::visIgraph()` example](https://www.rdocumentation.org/packages/visNetwork/versions/2.0.3/topics/visNetwork-igraph) -- this functions looks very promising for two key reasons: 1) it speeds up the rendering of networks, which can be slow; 2) since a sensible layout is already determined `vizNetwork`'s physics simulation can be turned off, which enables one to move nodes around without affecting all the other nodes. (If you turn off the physics simulation without a predetermined network layout, you will end up with a random, messy collection of nodes.)

[example of greying out distance nodes](https://rstudio-pubs-static.s3.amazonaws.com/157501_93a72a58ec614946901e10edf78c1384.html) (can be set by degree) -- this is a nice feature since looking at the whole network at once can be overwhelming

Notes: [`DependenciesGraph`](https://github.com/datastorm-open/DependenciesGraphs) is a package by the same author to plot function dependencies within a package. However it not working for me, and therefore I am continuing to use `functionMap` to determine the function dependencies and then plot with `vizNetwork`. (With `DependenciesGraph::funDependencies(find.funs("package:dplyr"))` I only get exported functions; with `envirDependencies()` I get all the functions but no edges.)

I also checked out [`mvbutils::foodweb`](https://www.rdocumentation.org/packages/mvbutils/versions/2.7.4.1/topics/foodweb) -- the function used by `DependenciesGraph::funDependencies` to find functions. It also is generally not working for me. I get lots of errors and occasionally only the exported functions, but haven't tried all the parameters. 

**Omayma's Notes**

[`networkD3`](http://christophergandrud.github.io/networkD3/) -- D3 JavaScript Network Graphs from R
