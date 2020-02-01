## Sources
- [The Call Stack](https://developer.mozilla.org/en-US/docs/Glossary/Call_stack)
- [Error Messages && Debugging](https://codeburst.io/javascript-error-messages-debugging-d23f84f0ae7c)
- [Understanding JavaScript Call Stack](https://www.freecodecamp.org/news/understanding-the-javascript-call-stack-861e41ae61d4/)

## The Call Stack

> A call stack is a mechanism for an interpreter (like the JavaScript interpreter in a web browser) to keep track of its place in a script that calls multiple functions — what function is currently being run and what functions are called from within that function, etc.

JavaScript will read from top to bottom, looking for a global level function being called. When it finds one, it will add it to the stack and begin running the code from that function. If any functions are invoked inside that function, then it will add those to the stack and begin running that code when it gets there. Once it finishes up that code, it will remove it from the stack and return to running the first function. Once all functions are run, the call stack is emptied.

In short, it uses the LIFO principle, or Last In, First Out. Meaning that the last function that gets pushed into the stack is the first to be pop out, when the function returns.

## Debugging

When JS runs the call stack, there a lots of potential problems that could arise, halting the progress of the script. Luckily, the console will usually throw some errors that can be really helpful when trying to debug our code.

- **Reference Errors** | when you try to use a variable that is not yet declared. Also common when using `const` and `let`.
- **Syntax Errors** | this occurs when you have something that cannot be parsed in terms of syntax.
- **Range Errors** | whe you try to manipulate an object with some kind of length and give it an invalid length.
- **Type Errors** | the types (number, string and so on) you are trying to use or access are incompatible, like accessing a property in an undefined type of variable.