# Flexbox and Templating
## Sources
- [CSS Tricks](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Flexbox Froggy](https://flexboxfroggy.com/)
- [Tutorialzine: Handlebars](https://tutorialzine.com/2015/01/learn-handlebars-in-10-minutes)

## Flexbox

> The Flexbox Layout (Flexible Box) Module aims at providing a more efficient way to lay out, align and distribute space among items in a container, even when their size is unknown and/or dynamic (thus the word "flex").

Flexbox is most appropriate to use on the components of an application and small-scale layouts, while _Grid_ is better for larger scale layouts.

It is a whole module, not a single property, so it has its own set of properties that can apply to a container or on the items themselves. Regular layouts are based on block/inline flow elements, but the flex layout is based on "flex-flow" directions.
- **display** | defines a flex container and enables flex content for the direct children | `display: flex;`
- **order** | by default, flex items are laid out in source order, but the order property can control the order that the items appear in the flex container | `order: <integer>; /*default 0*/`
- **flex-direction** | establishes the main-axis, and defines the direction that flex items are placed in the flex container | `flex-direction: row | row-reverse | column | column-reverse`
- **flex-grow** | defines the ability for a flex item to grow if necessary, it accepts a unitless value that indicates the proportion | `flex-grow: <number>; /*default 0*/`
- **flex-wrap** | by default, flex items will all try to fit on one line, this property allows you to change that | `flex-wrap: nowrap | wrap | wrap-reverse;`
- **flex-shrink** | defines the ability of a flex-item to shrink if necessary | `flex-shrink: <number>; /*default 1*/`
- **flex-flow** | shorthand for flex-direction and flex-flow, applies to parent flex container element | `flex-flow: <'flex-direction'> || <'flex-wrap'>;`
- **flex-basis** | defines the default size of an element before the remaining space is distributed, takes a value of a length or a keyword | `flex-basis: <length> | auto; /*default auto*/`
- **justify-content** | defines alignment along the main axis | `justify-content: flex-start | flex-end | center | space-between | space-around | space-evenly | start | end | left | right ... + safe | unsafe;`
- **flex** | shorthand for flex-grow, flex-shrink, and flex-basis combined _this is recommended over using the individual properties_ | ` flex: none | [ <'flex-grow'> <'flex-shrink'>? || <'flex-basis'> ];`
- **align-self** | allows the default alignment to be overridden for the individual flex items | `align-self: auto | flex-start | flex-end | center | baseline | stretch;`
- **align-items** | defines the default behavior for how flex items are laid out along the cross axis on the current line | `align-items: stretch | flex-start | flex-end | center | baseline | first baseline | last baseline | start | end | self-start | self-end + ... safe | unsafe;`
- **align-content** | aligns a flex container's lines within when there is extra space in the cross-axis | `align-content: flex-start | flex-end | center | space-between | space-around | space-evenly | stretch | start | end | baseline | first baseline | last baseline + ... safe | unsafe;`