## Predictions (Task 1)

| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | 100 | 101 |
| C2 | 99 | 102 |
| C3 | 5 | 1 |
| C4 | true | true |
| C5 | false | false |
| Order of D1 to D5 | D1, D2, D3, D4, D5 | D1, D2, D3, D5, D4 |

other() started at 1 because every call to makeCounter creates its own private count variable. nextId and other do not share a counter, so nextId kept counting from 100 while other started from 0.

D4 appeared last because setTimeout hands the function to the browser to run later, and JavaScript continues with the next line (D5) without waiting.

## Hoisting

Error: Uncaught ReferenceError: Cannot access 'isPass' before initialization

A function declaration like percent is hoisted, so it can be called before it is written. An arrow function stored in a const like isPass does not exist until its line runs, so calling it earlier gives an error.

## this

read should be written as a short method, read() { return this.label; }, because an arrow function has no this of its own. Inside an arrow function this does not point to the object, so this.label is undefined.

## Objects and JSON (Task 2)
1. G2 and G3 look similar. Why did only G3 change the original object?
because g3 is not the same copy it is a reference to the original object, so when you change g3, it changes the original object as well. G2 is a copy of the original object, so changing it does not affect the original.

2. Why is F2 undefined, and how would you fix it?
becaue an arroe function does not have its own 'this' context, so it cannot access the 'this' of the object it is defined in. To fix it, you can use a regular function instead of an arrow function.
3. When is ?? better than || ?
?? is better than || when you want to check for null or undefined values specifically, rather than falsy values in general. The || operator will return the right-hand side if the left-hand side is any falsy value (like 0, "", false, null, undefined), while ?? will only return the right-hand side if the left-hand side is null or undefined.

4. Which error name did JSON.parse produce for single-quoted text?
SyntaxError. JSON.parse throws a SyntaxError because JSON requires double quotes for strings, and single quotes are not valid in JSON syntax.

5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?
localStorage can only store strings, so if you want to store objects or arrays, you need to convert them to a string format. JSON.stringify converts a JavaScript object or array into a JSON string, which can then be stored in localStorage. When you retrieve the data from localStorage, you can use JSON.parse to convert the JSON string back into a JavaScript object or array. This allows you to effectively store and retrieve complex data structures in localStorage.

## Sorting

Sorting the original records array changes the actual data because
the sort() method modifies the original array. Using [...records]
creates a copy, so sorting does not affect the original data.

## Validation
The ^ and $ anchors ensure that the entire course code matches the required pattern; without ^, a valid course code at the end of a longer string can still be accepted.

## Storage and security

1. The hostile record did not appear because the application validates stored records when loading data and rejects invalid records.

2. The two defences are validating data on load and using textContent to display user data safely instead of treating it as HTML.

3. Client-side validation alone is never enough because users can bypass browser checks and manipulate stored data. The server must also validate data.

## Bug log (Task 7)

| # | Symptom (What I Saw) | Cause | Fix |
|---|---|---|---|
| 1 | `double(4)` returned `undefined` instead of `8`. | The arrow function did not return the multiplication result. | Added `return` to return `n * 2`. |
| 2 | Numbers were sorted in the wrong order. | The default `sort()` method compares numbers as strings. | Added `(a, b) => a - b` for numeric sorting. |
| 3 | `isPass(50)` returned `false` instead of `true`. | The condition used `>` instead of `>=`. | Changed the condition to `percentage >= 50`. |
| 4 | `total([1, 2, 3])` returned an incorrect result. | The loop used `<=` and accessed an index outside the array. | Changed `i <= numbers.length` to `i < numbers.length`. |
| 5 | `average([])` caused an error instead of returning `0`. | The `reduce()` method had no initial value and the empty array was not handled. | Added an empty-array check and an initial value of `0`. |
| 6 | `removeId()` returned incorrect records. | The filter callback used assignment (`=`) instead of comparison. | Used `item.id !== id` to remove the matching record. |
| 7 | `cheapNames()` returned `undefined` instead of an array. | The `forEach()` method does not return a new array. | Used `map()` to return an array of names. |
| 8 | The original record was also changed. | The copy variable referenced the original object. | Used `{ ...record }` to create a separate object copy. |
| 9 | Invalid JSON caused an error. | `JSON.parse()` was not protected against invalid JSON. | Added `try/catch` to handle errors and return an empty array. |
| 10 | `CIT3315` was accepted as a valid course code. | The regular expression did not check the beginning and end of the complete string. | Added `^` and `$` anchors to validate the entire course code. |