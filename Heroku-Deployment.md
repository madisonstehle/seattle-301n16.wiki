## Sources:
- [Getting Started on Heroku](https://devcenter.heroku.com/articles/getting-started-with-nodejs)
- [Node.js for Beginners](https://howtonode.org/deploy-blog-to-heroku)

## Node.js

> Node.js is an open source, cross-platform runtime environment, which allows you to build server-side and networking applications. It's written in JavaScript and can be run within the Node.js runtime on any platform. 

A very tiny server:
```js
var http = require("http");

http.createServer(function(request, response) {
  response.writeHead(200, {"Content-Type": "text/plain"});
  response.write("It's alive!");
  response.end();
}).listen(3000);
```
It can be moved from local to World Wide Web by using the Heroku cloud platform service. We need to create a `package.json` file so that we can connect third party dependencies to determine a MIME-type. We also need to create a `send404()` function to handle the sending of a 404 error when the requested file doesn't exist. Another aspect is the `sendPage()` function that can write the header and send the contents of the file. In the example above, we set the port as 3000, but for it to run WWW, Heroku sets a dynamically assigned port number to the app.