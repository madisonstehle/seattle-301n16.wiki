## Sources
- [Concepts of Functional Programming](https://medium.com/the-renaissance-developer/concepts-of-functional-programming-in-javascript-6bc84220d2aa)
- [Refactoring JS for Performance and Readability](https://dev.to/healeycodes/refactoring-javascript-for-performance-and-readability-with-examples-1hec)
- [Recursion in Functional JS](https://www.sitepoint.com/recursion-functional-javascript/)

## Functional Programming

One of the basics of functional programming is writing **pure functions**. This creates situations where the code is easier to test. Functions are pure if they:
- Return the same result given the same arguments (aka deterministic)
- Do not cause any observable side effects

There is also the idea of functions as being **first-class entities**, which means that they are also treated as values AND used as data. This allows us to:
- refer to it from constants and variables
- pass it as a parameter to other functions
- return it as a result from other functions

## Refactoring

### Strategies for easier-to-read code
- Return early from functions
- Cache variables so functions can be read like sentences
- Check for Web APIs before implementing your own functionality

## New Concepts!
**Recursion** | a technique for iterating over an operation by having a function call itself repeatedly until it arrives at a result. Most loops can be rewritten in a recursive style, and in some functional languages this approach to looping is the default

**Hash Functions** | Used to map a given key to a location in the hash table
