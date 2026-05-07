# How Generics Help You Build Reusable, Type-Safe Code

## Introduction

Generics are how TypeScript lets you write a single function or class that works with many types, without giving up type safety. Instead of duplicating logic for each type, or reaching for `any` and losing the safety net, you parameterize the type itself.

## The Problem Generics Solve

Imagine a function that returns the first element of an array. Without generics, you have two bad options.

```ts
function firstNumber(arr: number[]): number {
  return arr[0];
}

function firstString(arr: string[]): string {
  return arr[0];
}
```

That's duplication. The other option is `any`, which throws away type information entirely.

```ts
function first(arr: any[]): any {
  return arr[0];
}
```

The caller now has no idea what type came back.

## Generics in Action

A generic function uses a type parameter, conventionally named `T`, that gets filled in by the caller or inferred from the argument.

```ts
function first<T>(arr: T[]): T {
  return arr[0];
}

const n = first([1, 2, 3]);
const s = first(["a", "b", "c"]);
```

`n` is a `number`, `s` is a `string`. One implementation, full type safety, no duplication.

## Generic Constraints

Sometimes you need the generic type to have specific properties. Constraints, written with `extends`, narrow what `T` can be while still keeping it flexible.

```ts
function getLength<T extends { length: number }>(item: T): number {
  return item.length;
}

getLength("hello");
getLength([1, 2, 3]);
```

Both work because strings and arrays both have a `length` property. Passing a number would fail at compile time.

## Multiple Type Parameters

Generics can also describe relationships between two or more values. Here, `K` must be a key of `T`, so the compiler verifies the key actually exists.

```ts
function getProperty<T extends object, K extends keyof T>(
  obj: T,
  key: K
): T[K] {
  return obj[key];
}

const user = { id: 1, name: "Jane" };
const name = getProperty(user, "name");
```

`name` is correctly typed as `string`, and `getProperty(user, "email")` would be a compile error.

## Generic Classes

Classes can be generic too, which is how containers like arrays, maps, and promises stay type-safe.

```ts
class Box<T> {
  constructor(public value: T) {}
  unwrap(): T {
    return this.value;
  }
}

const numberBox = new Box(42);
const labelBox = new Box("hello");
```

## Conclusion

Generics let you write code once and reuse it across types without the safety penalty of `any`. They're the foundation of every reusable utility, container, and library helper in TypeScript. Whenever you find yourself copy-pasting a function for a new type, that's the signal to reach for a generic.