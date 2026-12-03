D1, D2, D3, D5, D4
## Hoisting

Error: Uncaught ReferenceError: Cannot access 'isPass' before initialization

A function declaration can be called before it is written, but a const arrow function cannot be used before its line runs.
## this

F2 is undefined because an arrow function has no this of its own, so read should be written as a short method like read() { return this.label; }.