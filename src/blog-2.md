# How do `Generics` allow you to build reusable components and functions that stay strictly typed regardless of the data structures passed in?

## Introduction

Generics are one of the most powerful features of TypeScript. They allow developers to create reusable components and functions while preserving strict type safety.

## Why Use Generics?

Without generics, developers may need to write duplicate code for different data types.

Example without generics:

```ts
function getString(value: string): string {
  return value;
}

function getNumber(value: number): number {
  return value;
}
```

This creates unnecessary repetition.

## Using Generics

Generics solve this problem.

```ts
function getValue<T>(value: T): T {
  return value;
}
```

Now the same function works with any type.

```ts
getValue<string>("Hello");
getValue<number>(100);
```

## Generic Arrays

```ts
function getFirstElement<T>(arr: T[]): T {
  return arr[0];
}
```

Example:

```ts
getFirstElement<number>([1, 2, 3]);
getFirstElement<string>(["A", "B", "C"]);
```

## Benefits of Generics

- Reusable code
- Better type safety
- Cleaner codebase
- Easier maintenance
- Strong IDE support

## Conclusion

Generics help developers write flexible and reusable TypeScript code without sacrificing type safety. They are essential for building scalable applications.
