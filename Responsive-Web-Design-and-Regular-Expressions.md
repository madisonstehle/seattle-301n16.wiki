## Sources:
- [CSS Grid Garden](https://cssgridgarden.com/)
- [Regex Tutorial](https://medium.com/factory-mind/regex-tutorial-a-simple-cheatsheet-by-examples-649dc1c3f285)
- [RegExr](https://regexr.com/)
- [Regex 101](https://regex101.com/)

## CSS Flexbox Grid
- `grid-column-start`
- `grid-column-end`
- `grid-column` | shorthand for grid column start and end
- `grid-row-start`
- `grid-row-end`
- `grid-row` | shorthand for grid row start and end
- `grid-template-rows`
- `grid-template-columns`
- `grid-template` | shorthand for grid template rows and columns

## Regex

> Regular expressions (regex or regexp) are extremely useful in extracting information from any text by searching for one or more matches of a specific search pattern (i.e. a specific sequence of ASCII or unicode characters).

Some basic syntax includes:

### Anchors:
```js
^The        // matches any string that starts with The
end$        // matches a string that ends with end
^The end$   // exact string match (starts and ends with The end)
roar        // matches any string that has the text roar in it
```

### Quantifiers:
```js
abc*        // matches a string that has ab followed by zero or more c
abc+        // matches a string that has ab followed by one or more c
abc?        // matches a string that has ab followed by zero or one c
abc{2}      // matches a string that has ab followed by 2 c
abc{2,}     // matches a string that has ab followed by 2 or more c
abc{2,5}    // matches a string that has ab followed by 2 up to 5 c
a(bc)*      // matches a string that has a followed by zero or more copies of the sequence bc
a(bc){2,5}  // matches a string that has a followed by 2 up to 5 copies of the sequence bc
```