# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```
## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:
- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf). 

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response

#### .indexOf()
The `.indexOf()` method looks through an **array** and returns the first index where a specific element appears. It takes one main parameter for the value you’re looking for and an optional one for where to start searching. It returns the index of that value, or `-1` if it’s not found. This method only works for **exact matches**, not conditions. It does not change the original array. You’d use `.indexOf()` when you know the exact value you want to find, like checking if a **number or string** is in the list.
#### Example:
```js
const fruits = ['apple', 'banana', 'cherry'];
console.log(fruits.indexOf('banana')); // 1
console.log(fruits.indexOf('pear'));   // -1
```
#### .findIndex()
The `.findIndex()` method also searches an **array**, but instead of looking for a specific value, it uses a **testing function** to find the first element that meets a condition. It takes one parameter for a callback function that returns `true` or `false` for each item and returns the **index** of the first match, or `-1` if nothing matches. It does not change the original array. You’d use `.findIndex()` when you need to find something based on a condition, like finding the first even number.
#### Example:
```js
const numbers = [3, 7, 12, 8];
const result = numbers.findIndex(num => num > 10);
console.log(result); // 2 (because 12 is the first number > 10)
```
#### Difference between `.indexOf()` and `findIndex()`
The main difference is that `.indexOf()` looks for an **exact value**, while `.findIndex()` lets you search using a **condition or test function**. Both return the index of the first match and don’t change the original array but `.findIndex()` is more flexible when you need to check for something more complex than an exact match.
