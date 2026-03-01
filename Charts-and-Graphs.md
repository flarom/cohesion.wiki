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

<br>
<br>

## Flowcharts
Flowcharts are used to represent processes, decisions, or system structures in a visual way.  
Like graphs, flowcharts also make use of the document block feature.

A flowchart block can be created using the `[!FLOWCHART]` header:

```Markdown
> [!FLOWCHART]
> start(Start)
> step1[Do you want to continue?]
> yes{Proceed}
> no{Stop}
> end(End)
>
> start -> step1
> step1(Yes) -> yes
> step1(No) -> no
> yes -> end
> no -> end
```

### Shapes
Flowcharts support multiple node shapes:

- `()` rounded rectangle, used for start or end
- `[]` standard rectangle, used for steps
- `{}` diamond, used for decisions

### Edges
Connections between nodes are declared with the `->` operator.

Optional labels can be provided inside parentheses:

```Markdown
> [!FLOWCHART]
> q1[Hungry?]
> eat{Eat something}
> skip{Skip meal}
> end(Done)
>
> q1(Yes) -> eat
> q1(No) -> skip
> eat -> end
> skip -> end
```

### Directions
By default, flowcharts are rendered horizontally (left to right).

The direction can be specified after the colon in the header:

```Markdown
> [!FLOWCHART:tb]
> start(Begin)
> task[Do something]
> end(Finish)
>
> start -> task
> task -> end
```

```Markdown
> [!FLOWCHART:lr]
> start(Begin)
> task[Do something]
> end(Finish)
>
> start -> task
> task -> end
```

<br>
<br>

## Progress bar
Progress bars are used to indicate a percentage.

A simple progress bar can be created using the `/progress` slash command, and uses the syntax `[!progress value min max "label"]`

### Examples
- `[!progress 50]` A progress bar at 50%
- `[!progress 100]` A complete progress bar
- `[!progress 10 0 10]` A progress bar with the minumum value of 0 and the maximum value of 10, with the value 10, resulting in 100%.
- `[!progress -5 -10 0]` A progress bar using negative numbers.
- `[!progress 25 "{1}"]` A progress bar at 25%, with a label showing the first value
- `[!progress 75 0 100 "{1}/{3}"]` A progress bar at 75%, with a label showing the first value and the third value
- `[!progress 16 0 20 "{%}%"]` A progress bar showing the percentage.

