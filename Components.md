## Sources

- [EJS Partials](https://medium.com/@henslejoseph/ejs-partials-f6f102cb7433)
- [Intro to EJS - Partials (Video)](https://www.youtube.com/watch?v=3_xEEH4fTEk&t=0s&index=7&list=PL7sCSgsRZ-slYARh3YJIqPGZqtGVqZRGt)

## Partials

Partials are a lot like functions. With them, you can use the same EJS accross multiple views. You can simply make a descriptively named EJS file, preferably inside a folder named partials, and then you can include that file in other views with `<%- include(PARTIAL_FILE_PATH) %>`.