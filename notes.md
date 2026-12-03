D1, D2, D3, D5, D4
## Hoisting

Error: Uncaught ReferenceError: Cannot access 'isPass' before initialization

A function declaration can be called before it is written, but a const arrow function cannot be used before its line runs.
## this

F2 is undefined because an arrow function has no this of its own, so read should be written as a short method like read() { return this.label; }.
## Objects and JSON (Task 2)

1. G2 and G3 look similar. Why did only G3 change the original object?
Answer: G2 used spread, which made a real copy. G3 just gave the same object a second name, so changing it changed the original.

2. Why is F2 undefined, and how would you fix it?
Answer: An arrow function has no this of its own. I would write read() { return this.label; } as a method.

3. When is ?? better than || ?
Answer: When 0 is a real value, like a mark of 0. ?? keeps 0, but || replaces it.

4. Which error name did JSON.parse produce for single-quoted text?
Answer: SyntaxError.

5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?
Answer: JSON.stringify turns an object into text so it can be saved, and JSON.parse turns the text back into an object.## Sorting

(Write one sentence in your own words: what happened to records[0].id and why.)