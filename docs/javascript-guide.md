JavaScript Complete Guide

Beginner to Advanced Developer Documentation

JavaScript is a powerful programming language used to create interactive websites, web applications, server-side applications and modern software.

---

1. Introduction to JavaScript

JavaScript is one of the core technologies of web development.

The three main web technologies are:

- HTML — Structure
- CSS — Styling
- JavaScript — Functionality and Interactivity

Example:

<button onclick="alert('Hello World!')">
  Click Me
</button>

2. Adding JavaScript to HTML

Inline JavaScript

<button onclick="showMessage()">Click</button>

<script>
function showMessage() {
    alert("Hello Developer!");
}
</script>

Internal JavaScript

<script>
console.log("Hello JavaScript!");
</script>

External JavaScript

HTML:

<script src="script.js" defer></script>

JavaScript:

console.log("External JavaScript Loaded!");

External JavaScript is recommended for maintainable projects.

3. Variables

Variables store information.

let

let username = "Suraj";
username = "Developer";

console.log(username);

const

const country = "India";

console.log(country);

var

var age = 25;
console.log(age);

Prefer "const" by default and use "let" when reassignment is necessary. Avoid "var" in modern JavaScript.

4. JavaScript Data Types

JavaScript has several data types.

String

let name = "Suraj";

Number

let age = 25;
let price = 99.99;

Boolean

let isActive = true;

Undefined

let result;
console.log(result);

Null

let selectedItem = null;

Array

let colors = ["Red", "Green", "Blue"];

Object

let user = {
    name: "Suraj",
    age: 25,
    country: "India"
};

5. Operators

Arithmetic Operators

let a = 20;
let b = 10;

console.log(a + b);
console.log(a - b);
console.log(a * b);
console.log(a / b);
console.log(a % b);
console.log(a ** 2);

Comparison Operators

console.log(10 > 5);
console.log(10 < 5);
console.log(10 === 10);
console.log(10 !== 5);
console.log(10 >= 10);

Logical Operators

let age = 25;

console.log(age >= 18 && age <= 60);
console.log(age < 18 || age > 60);
console.log(!(age === 25));

Use "===" and "!==" for strict comparisons.

6. Conditional Statements

if and else

let age = 20;

if (age >= 18) {
    console.log("Adult");
} else {
    console.log("Minor");
}

else if

let marks = 85;

if (marks >= 90) {
    console.log("Grade A+");
} else if (marks >= 80) {
    console.log("Grade A");
} else {
    console.log("Keep Learning");
}

Switch

let day = 2;

switch (day) {
    case 1:
        console.log("Monday");
        break;

    case 2:
        console.log("Tuesday");
        break;

    default:
        console.log("Unknown Day");
}

7. Loops

for Loop

for (let i = 1; i <= 5; i++) {
    console.log(i);
}

while Loop

let i = 1;

while (i <= 5) {
    console.log(i);
    i++;
}

do...while Loop

let number = 1;

do {
    console.log(number);
    number++;
} while (number <= 5);

for...of

const fruits = ["Apple", "Mango", "Banana"];

for (const fruit of fruits) {
    console.log(fruit);
}

8. Functions

Functions are reusable blocks of code.

Basic Function

function greet() {
    console.log("Hello Developer!");
}

greet();

Function Parameters

function greetUser(name) {
    console.log("Hello " + name);
}

greetUser("Suraj");

Return Statement

function add(a, b) {
    return a + b;
}

const result = add(10, 20);
console.log(result);

Arrow Functions

const multiply = (a, b) => {
    return a * b;
};

console.log(multiply(5, 4));

9. Arrays

Arrays store multiple values.

const fruits = ["Apple", "Mango", "Banana"];

console.log(fruits[0]);

fruits.push("Orange");
fruits.pop();

console.log(fruits.length);

Important Array Methods

const numbers = [1, 2, 3, 4, 5];

console.log(numbers.map(n => n * 2));

console.log(numbers.filter(n => n > 2));

console.log(numbers.find(n => n > 3));

console.log(numbers.includes(3));

console.log(numbers.reduce((sum, n) => sum + n, 0));

Other useful methods:

- forEach()
- findIndex()
- some()
- every()
- slice()
- splice()
- sort()
- reverse()
- join()
- concat()

10. Objects

Objects store data in key-value pairs.

const person = {
    name: "Suraj",
    age: 25,
    city: "India"
};

console.log(person.name);
console.log(person.age);

person.age = 26;

person.country = "India";

Object Destructuring

const { name, age } = person;

console.log(name, age);

Object Methods

console.log(Object.keys(person));
console.log(Object.values(person));
console.log(Object.entries(person));

11. String Methods

let text = "JavaScript Developer";

console.log(text.length);
console.log(text.toUpperCase());
console.log(text.toLowerCase());
console.log(text.includes("Script"));
console.log(text.slice(0, 10));
console.log(text.replace("Developer", "Expert"));
console.log(text.trim());

Template Literals

const name = "Suraj";
const age = 25;

console.log(`My name is ${name} and I am ${age} years old.`);

12. DOM Manipulation

DOM stands for Document Object Model.

JavaScript uses the DOM to access and modify HTML elements.

Selecting Elements

document.getElementById("title");

document.querySelector(".card");

document.querySelectorAll(".item");

Changing Content

const title = document.querySelector("#title");

title.textContent = "Welcome!";

Changing Styles

title.style.color = "blue";
title.style.fontSize = "30px";

Creating Elements

const paragraph = document.createElement("p");

paragraph.textContent = "Hello JavaScript!";

document.body.appendChild(paragraph);

13. JavaScript Events

Events allow websites to respond to user actions.

<button id="myButton">Click Me</button>

<script>
const button = document.getElementById("myButton");

button.addEventListener("click", () => {
    alert("Button Clicked!");
});
</script>

Important events:

- click
- dblclick
- mouseover
- mouseout
- keydown
- keyup
- input
- change
- submit
- load
- scroll

14. Form Validation

<form id="myForm">
    <input id="username" type="text" required>
    <button type="submit">Submit</button>
</form>

<script>
const form = document.getElementById("myForm");

form.addEventListener("submit", (event) => {
    event.preventDefault();

    const username = document
        .getElementById("username")
        .value.trim();

    if (username === "") {
        alert("Please enter your name.");
        return;
    }

    alert(`Welcome ${username}!`);
});
</script>

15. ES6+ Features

Modern JavaScript includes powerful features.

let and const

const name = "Suraj";
let score = 100;

Spread Operator

const first = [1, 2, 3];
const second = [...first, 4, 5];

console.log(second);

Rest Parameters

function sum(...numbers) {
    return numbers.reduce((total, n) => total + n, 0);
}

console.log(sum(1, 2, 3, 4));

Default Parameters

function greet(name = "Developer") {
    return `Hello ${name}`;
}

Optional Chaining

const user = {};

console.log(user.profile?.email);

Nullish Coalescing

const username = null;

console.log(username ?? "Guest");

16. Scope and Closures

Global Scope

const website = "My Website";

function showWebsite() {
    console.log(website);
}

Function Scope

function test() {
    const message = "Hello";
    console.log(message);
}

Closure

function counter() {
    let count = 0;

    return function () {
        count++;
        return count;
    };
}

const increment = counter();

console.log(increment());
console.log(increment());

A closure allows an inner function to access variables from its outer function scope.

17. Error Handling

try {
    const result = riskyOperation();
    console.log(result);
} catch (error) {
    console.error(error.message);
} finally {
    console.log("Operation finished.");
}

Throwing Errors

function divide(a, b) {
    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }

    return a / b;
}

18. Promises

Promises represent the eventual completion or failure of an asynchronous operation.

const promise = new Promise((resolve, reject) => {
    const success = true;

    if (success) {
        resolve("Operation successful");
    } else {
        reject(new Error("Operation failed"));
    }
});

promise
    .then(result => console.log(result))
    .catch(error => console.error(error))
    .finally(() => console.log("Finished"));

19. Async and Await

async function getData() {
    try {
        const response = await fetch(
            "https://jsonplaceholder.typicode.com/users"
        );

        if (!response.ok) {
            throw new Error("Request failed");
        }

        const data = await response.json();

        console.log(data);
    } catch (error) {
        console.error(error.message);
    }
}

getData();

20. Fetch API

Fetch API is used to make HTTP requests.

GET Request

async function getUsers() {
    const response = await fetch(
        "https://jsonplaceholder.typicode.com/users"
    );

    if (!response.ok) {
        throw new Error("Failed to fetch users");
    }

    return await response.json();
}

POST Request

async function createPost() {
    const response = await fetch(
        "https://jsonplaceholder.typicode.com/posts",
        {
            method: "POST",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify({
                title: "My First Post",
                body: "Learning JavaScript",
                userId: 1
            })
        }
    );

    if (!response.ok) {
        throw new Error("Failed to create post");
    }

    return await response.json();
}

21. JSON

JSON stands for JavaScript Object Notation.

const user = {
    name: "Suraj",
    age: 25
};

const jsonData = JSON.stringify(user);

console.log(jsonData);

const convertedData = JSON.parse(jsonData);

console.log(convertedData.name);

22. Local Storage

Local Storage stores data in the browser.

localStorage.setItem("username", "Suraj");

const username = localStorage.getItem("username");

console.log(username);

localStorage.removeItem("username");

// localStorage.clear();

Do not store passwords, authentication secrets or sensitive personal information in Local Storage.

23. Date and Time

const now = new Date();

console.log(now);
console.log(now.getFullYear());
console.log(now.getMonth());
console.log(now.getDate());
console.log(now.getHours());
console.log(now.getMinutes());

Note: getMonth() starts from zero.

24. Math Object

console.log(Math.round(4.6));
console.log(Math.floor(4.9));
console.log(Math.ceil(4.1));
console.log(Math.max(10, 20, 30));
console.log(Math.min(10, 20, 30));
console.log(Math.sqrt(64));
console.log(Math.random());

25. Modules

Modules help organize JavaScript into separate files.

math.js

export function add(a, b) {
    return a + b;
}

export const PI = 3.14159;

main.js

import { add, PI } from "./math.js";

console.log(add(10, 20));
console.log(PI);

HTML:

<script type="module" src="main.js"></script>

26. Classes and OOP

class Person {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }

    introduce() {
        return `My name is ${this.name}`;
    }
}

const person = new Person("Suraj", 25);

console.log(person.introduce());

Inheritance

class Developer extends Person {
    constructor(name, age, skill) {
        super(name, age);
        this.skill = skill;
    }

    code() {
        return `${this.name} is learning ${this.skill}`;
    }
}

27. JavaScript Prototypes

JavaScript uses prototype-based inheritance.

function User(name) {
    this.name = name;
}

User.prototype.greet = function () {
    return `Hello ${this.name}`;
};

const user = new User("Suraj");

console.log(user.greet());

28. Event Delegation

Event delegation allows a parent element to handle events from its child elements.

document
    .getElementById("list")
    .addEventListener("click", (event) => {

        if (event.target.matches("li")) {
            console.log(event.target.textContent);
        }
    });

29. Debouncing

Debouncing delays function execution until a specified period has passed without another call.

function debounce(callback, delay) {
    let timer;

    return function (...args) {
        clearTimeout(timer);

        timer = setTimeout(() => {
            callback.apply(this, args);
        }, delay);
    };
}

const search = debounce((value) => {
    console.log("Searching:", value);
}, 500);

30. Throttling

Throttling limits how often a function can execute.

function throttle(callback, delay) {
    let lastExecution = 0;

    return function (...args) {
        const now = Date.now();

        if (now - lastExecution >= delay) {
            lastExecution = now;
            callback.apply(this, args);
        }
    };
}

31. JavaScript Performance Best Practices

1. Avoid unnecessary DOM updates.
2. Use efficient array methods.
3. Remove unused event listeners.
4. Avoid unnecessary global variables.
5. Use asynchronous operations appropriately.
6. Optimize large loops when needed.
7. Avoid memory leaks.
8. Use lazy loading when appropriate.
9. Handle errors properly.
10. Keep code modular and readable.

32. Security Best Practices

1. Never expose private API keys in frontend code.
2. Avoid inserting untrusted content using innerHTML.
3. Validate user input.
4. Use HTTPS.
5. Protect authentication tokens.
6. Avoid unsafe dynamic code execution.
7. Use secure server-side authorization.
8. Protect against Cross-Site Scripting (XSS).
9. Never trust client-side validation alone.

33. JavaScript Practice Projects

Beginner Projects:

- Digital Clock
- Calculator
- Number Guessing Game
- To-Do List
- Random Password Generator

Intermediate Projects:

- Weather Application
- Quiz Application
- Expense Tracker
- Notes Application
- Image Gallery

Advanced Projects:

- E-commerce Shopping Cart
- Movie Search Application
- Dashboard
- Real-Time Chat Interface
- Task Management Application

34. Useful JavaScript Resources

- MDN JavaScript: https://developer.mozilla.org/en-US/docs/Web/JavaScript
- JavaScript.info: https://javascript.info/
- W3Schools: https://www.w3schools.com/js/
- ECMAScript Specification: https://tc39.es/ecma262/
- FreeCodeCamp: https://www.freecodecamp.org/

---

Final Note

JavaScript mastery comes from understanding concepts, writing code, debugging errors and building real-world projects.

Learn consistently, practice regularly and build something useful.

Web Development Toolkit
Learn • Build • Practice • Improve
