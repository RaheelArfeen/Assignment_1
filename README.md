# Advanced Problem Solving with TypeScript and OOP

## Overview

This repository contains solutions to seven TypeScript problems along with two blog posts on TypeScript concepts. The assignment covers type safety, generics, interfaces, classes with inheritance, and array manipulation.

## Project Structure

```text
├── solutions.ts
├── blog-1.md
├── blog-2.md
└── README.md
```

## Problem Solutions

All solutions live in `solutions.ts` and follow the exact function names specified in the assignment.

| #   | Function             | Description                                                                 |
| --- | -------------------- | --------------------------------------------------------------------------- |
| 1   | `filterEvenNumbers`  | Returns the even numbers from an array                                      |
| 2   | `reverseString`      | Reverses a string                                                           |
| 3   | `checkType`          | Returns `"String"` or `"Number"` using a union type and type guards         |
| 4   | `getProperty`        | Generic function with `keyof` constraint to safely access object properties |
| 5   | `toggleReadStatus`   | Adds an `isRead` property to a `Book` object                                |
| 6   | `Student.getDetails` | Subclass of `Person` that returns formatted student details                 |
| 7   | `getIntersection`    | Returns elements present in both arrays                                     |

## Blog Posts

- **blog-1.md** — Why `any` is a type safety hole and why `unknown` (with type narrowing) is safer.
- **blog-2.md** — How generics enable reusable, strictly typed components.

## How to Run

Install TypeScript globally:

```bash
npm install -g typescript
```

Compile and run:

```bash
tsc solutions.ts
node solutions.js
```

## Author

Raheel Arfeen