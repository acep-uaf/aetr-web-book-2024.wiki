# Original goal

Dayne made a timeline of report releases using Excalidraw. He posted the figure and the Excalidraw JSON in Discord. These were copied into the report, but we thought it would be cool if Quarto could render the diagram itself.

# Quarto Diagram Rendering

Quarto doesn't do Excalidraw. [Quarto will render](https://quarto.org/docs/authoring/diagrams.html) Mermaid and Graphviz. 

## Mermaid

[mermaid](https://mermaid.js.org) is a "JavaScript based diagramming and charting tool that renders Markdown-inspired text definitions to create and modify diagrams dynamically." It can do [timelines](https://mermaid.js.org/syntax/timeline.html) and lots of other things like Gantt charts and pie charts. The instructions are in Markdown (Excalidraw uses JSON). There is an [online tool](https://mermaid.live) to build the instructions, but it is really coarse compared to Excalidraw

## Graphviz

[Graphviz](https://graphviz.org) is for graphing networks and relationships. It has its own DOT Language - a grammar for defining Graphviz nodes, edges, graphs, subgraphs, and clusters. This is a totally different type of thing than our timeline.

# Excalidraw

- https://excalidraw.com
- https://docs.excalidraw.com

> Since Excalidraw doesn't support server side rendering, it should be rendered only on client. The way to achieve this in next.js is using next.js dynamic import.

`next.js` does "React-based web applications with server-side rendering." It is possible to include something like this in Quarto. For instance, there is a process to [embed an Excalidraw window](https://blag.bapt.xyz/posts/maths-excalidraw/) in a Quarto webpage. That project is also [posted in quarto-dev](https://github.com/quarto-dev/quarto-cli/discussions/4144). But that isn't exactly what we wanted. 

# Final Solution

None of this seems right. So we render the timeline on https://excalidraw.com and export a PNG and copy it into place.
