Maestro is a presentation decision framework, meaning, it is intended to be a generic means of showing content based on outcomes from previous content.

It is intended to work with pages from the [Leaf framework](https://github.com/gravitypersists/leaf) (though not necessary). 

If you experience a page A, and this has two outcomes, you may define two results for these outcomes. Result A1 leads to page B, result A2 leads to C:

```
    A1 -> B
A < 
    A2 -> C
```

This expresses two possible paths through content, as A1B and A2B. The framework is to allow arbitrary paths amongst a graph of content such that complex paths may be defined, A1BD and A1CBD being the next step. 

For instance, C might be a page that reviews the content of page A in a more remedial way. C is only seen in outcome A2, whereas A, B, and D are all seen.

The determination for the path throughout the graph need not be limited to outcomes of the nodes, in fact, any logic should be used in determination of the path. If, for example, there is another data model which houses extra information that allows us to infer whether C is seen, this might be used in combination with the outcome of A to determine a path to B or C.

It is hopeful this will be represented in a visual format, authorable against a set of content, such that an author can "program" a reactionary experience.