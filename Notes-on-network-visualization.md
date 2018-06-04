Joyce 6/4/18
[`DependenciesGraph`](https://github.com/datastorm-open/DependenciesGraphs) package to plot function dependencies within a package -- not working for me -- with `funDependencies(find.funs("package:dplyr"))` I only get exported functions, with `envirDependencies()` I get all the functions but no edges

[`mvbutils::foodweb`] -- function used by `DependenciesGraph::funDependencies` to find functions, generally not working for me

[`vizNetwork`]()