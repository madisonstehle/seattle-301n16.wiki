## Sources:
- [What is Node.js?](https://www.sitepoint.com/an-introduction-to-node-js/)

## Node.js

> Node.js is an event-based, non-blocking, asynchronous I/O framework that uses Google’s V8 JavaScript engine and libuv library.

It is a JavaScript runtime - which means that it is a program that we can use to execute JS on our computers. Node.js is built on the V8 engine and has been enhanced with various features: file system API, HTTP library, and operating system-related utility methods. Basically, **it lets us run JavaScript on the server**.

It can also be used for bundling JS files and dependencies into static assets, running tests, code linting, style checking, and many more operations. When we say that node.js is _event-driven_, we mean that everything that happens in Node is a reaction to an event. This model allows Node to handle a large number of simultaneous connections.

This model also has limits, though. Errors should be handled correctly else the entire process might crash, and blocking I/O calls should be avoided.

Node is a good resource for creating apps that require real-time interaction, like chat sites or live-editing collaboration apps. It's also good for building APIs or for sites involving data streaming (because, with Node, you can process files while they're still being uploaded).