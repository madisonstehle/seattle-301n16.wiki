## Sources
- [EJS Tutorial](https://www.youtube.com/playlist?list=PL7sCSgsRZ-slYARh3YJIqPGZqtGVqZRGt)
- [EJS Docs](https://ejs.co/)
- [Node EJS](https://github.com/scotch-io/node-ejs)
- [EJS Walkthrough](https://scotch.io/tutorials/use-ejs-to-template-your-node-application)
- [Google Books API](https://developers.google.com/books/docs/v1/using#WorkingVolumes)

## EJS

EJS, or **Embedded JavaScript Templating** can be used to include repeatable parts of our site (partials) and pass data to our views. It is dependent on Express and can be installed using the same methods (`npm install`).

Create a folder to handle views and a file (index.ejs) to place your content in. You can set your view engine to EJS (`app.set('view engine', 'ejs');`). To render a basic route on a "home" path:
```js
app.get('/', function(req, res) {
     res.render('index');
});
```

Template literals to insert variables can be done with `<%= foo %>` syntax. Some features of EJS are 

- Fast compilation and rendering
- Simple template tags: <% %>
- Custom delimiters (e.g., use <? ?> instead of <% %>)
- Both server JS and browser support
- Static caching of intermediate JavaScript
- Static caching of templates
- Complies with the Express view system