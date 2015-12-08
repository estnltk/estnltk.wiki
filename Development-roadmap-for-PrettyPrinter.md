# Goals

* PrettyPrinter should be primary tool for visualising layers of `Text` objects. 
* It should provide simple and intuitive way to visualise layers
* It should support at least three types of output:
  * Output for coloured terminal
  * Plain HTML output together with CSS files
  * HTML + JavaScript output together with CSS files
* PrettyPrinter does not have to be fully optimised for performance and memory consumption
* PrettyPrinter should support 
  * Visualising layer elements
  * Visualising arc between between layer elements
* PrettyPrinter may support for placing HTML feedback elements such as dropdowns. 
  * However, storing the results is outside of the scope of PrettyPrinter. 
* PrettyPrinter does not have to support other more esoteric visualisation methods 

# General architecture

PrettyPrinter consists of three principal layers

## Specification of visualisation methods

This layer provides the interface how user can specify various visualisation elements for text
* What layer elements are decorated and how
* What layer elements are connected with arc and how arcs are decorated
* What feedback elements are added below/before/after/above the layer elements

The specification creates internal mapper functions that compute data for specified decorations given input text.

## Visualisation core

This layer takes in `Text` objects and output internal representation for text decorations. The internal representation consists of three tables: span table (`|id|start|end|`), span decoration table (`|id|span decorations|`) and arc decoration table (`|id1|id2| arc decoration|`).

The internal representation must be conflict free:
* Span ID-s in the span table are unique 
* Spans in the span table are inside the text 
* Spans in the span table cannot intersect with each other
* Spans in the span table are ordered increasingly by the start value
* All span ID values in the span and arc decoration tables exist in the span table
* All span ID values in the span decoration table are unique 
* All span ID pairs in the arc decoration table are unique 

## Dumb pretty printing routines
 
Dumb pretty print routines take the internal representation of decoration elements and converts them into the desired target output. Dumb pretty printing assumes that all decoration conflicts are resolved by the previous layer and thus one can directly convert internal representation into the output.     