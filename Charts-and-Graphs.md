Cohesion allows the creation of vector based charts and graphs. 

## Graphs
Used to display numeric data, graphs utilize from the document block feature, inherited from GFM's [Admonitions](../Basic-Markdown-Syntax#admonitions). A graph block can be created using the `[!GRAPH]` header:

```Markdown
> [!GRAPH]
> data 1, 50
> data 2, 25
> data 3, 25
```

The type of a graph can be declared after a colon:
```Markdown
> [!GRAPH:pizza]
> data 1, 50
> data 2, 25
> data 3, 25
```

```Markdown
> [!GRAPH:pie]
> data 1, 50
> data 2, 25
> data 3, 25
```

```Markdown
> [!GRAPH:bars]
> data 1, 50
> data 2, 25
> data 3, 25
```

If at least one line contains a `%` character after its value, all rendered values will contain a percentage character in the end.