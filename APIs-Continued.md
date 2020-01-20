## Sources
- [SuperAgent Docs](https://visionmedia.github.io/superagent/)
- [REST Conversation](https://gist.github.com/brookr/5977550)

## REST

REST is an "architectual style" that the web is built on. It creates definitions for resources that can provides some consistency in how those resources are communicated among machines. URLs (Uniform Resource Locator) tell the browser that there is a resource, and then the browser fetches a particular (usually human readable) web page respresentation of that resource. By using HTTP (Hypertext Transfer Protocol), machines could potentially communicate information with all other machines that can access the data.

The difficulty is that the resources are referred to by different "nouns" in every database, programming language, and other systems - which is why URLs are so important. Despite this, the concepts of HTTP and REST allows computers to use the same "verbs" (GET, PUT, DELETE, etc.) on various nouns - even if they are named differently (called **polymorphism**) - and allows humans to create systems better designed to communicate this way.