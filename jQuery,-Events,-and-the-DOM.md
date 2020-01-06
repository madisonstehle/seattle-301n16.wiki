# jQuery, Events, and The DOM

> Write less, do more.

jQuery is a JavaScript file or _library_ that you can include in your web page. It makes it easier to find, or query, elements and manipulate them by using CSS-style selectors. 

Like chart.js or any other library, you need to link it to your web page to use it, preferably using a CDN.

## Getting and Setting

Basic syntax for jQuery is: `$('selector').action()`, where
- `$` accesses jQuery
- `('selector')` finds the HTML elements
- `action()` is then performed on the element(s)

When you select one or more elements, a jQuery object is returned. This is known as a **matched set** or **jquery selection**.

Methods for getting content:

1. The `html()` method
    - This method will grab everything out of the HTML, _including the Markup_
    - `$('p').html();`
2. The `text()` method
    - This method will grab only the text content, without the HTML Markup
    - `$('p').text();`

The `html()` and `text()` methods can also change the content of the HTML elements by setting the desired content or value as the parameter of the method.

If your jQuery selection holds more than one element (for example, a set of `<li>`), it will retrieve ONLY the information from the first element in the set. To get the content of all the elements, use the method `each()`.
- As the `each()` method goes through the elements in a selection, you can access the current element using the `this` keyword. The keyword can also be used in `$(this)` format, which creates a new jQuery selection containing the current element.

## Looping & Chaining

In JS, you need a loop if you wanted to do the same thing to several elements. In jQuery, when a selector returns multiple elements, you can update all of them using the one method, and there is no need for a loop. This is known as **implicit iteration**.

You can use more than one jQuery method on the same selection by chaining them using dot notation. This can be done with most methods that are used to _update_ the selection, but the methods that _retrieve_ information cannot be chained.

## Is the page ready?

When using jQuery, best practice is to ensure that the HTML fully loads _before_ working with it. This is done by using:
```js
$(document).ready(function(){
    // jQuery code goes here
});
```
Because this is run so often, there is a shorthand version:
```js
$(function(){
    // jQuery code goes here
});
```

## Inserting Elements

Some jQuery methods to add new content _without deleting the existing content_ are:
- `append()` | inserts content at the end of the selected elements
- `prepend()` | inserts content at the beginning of the selected elements
- `after()` | inserts content after the selected elements. 
- `before()` | inserts content before the selected elements. 

## CSS

- The `css()` method
    - can be used to retrieve and set CSS property values
    - `$('p').css('background-color', 'blue');` selects the `background-color` property and sets its value to `blue`
    - **to set multiple properties, this method uses JSON syntax or object literal notation**
        - `css({'property':'value','property':'value',...});`

## Events

The `on()` method is used to handle all events. It takes two parameters:
1. The event you want to respond to
2. The code you want to run when that event occurs on any element in the matched set. This could be a named function or and anonymous one.

For example: 
```js
$("p").on("click", function() {
    alert("clicked");
    });
```
You can remove event handlers using the `off()` method.

Every event handling function receives an event object, which has methods and properties related to the event that occurred. These are placed as arguments to the function.
- `page X, pageY` | the mouse position (X and Y coordinates) at the time the event occurred, relative to the top left of the page
- `type` | the type of event (like 'click')
- `which` | the button or key that was pressed
- `data` | any data that was passed in when the event was bound
- `target` | the DOM element that initiated the event
- `timeStamp` | number of milliseconds from Jan 1st 1970. Does not work in firefox
- `preventDefault()` | prevents the default action of the event
- `stopPropagation()` | stop the event from bubbling up to other elements