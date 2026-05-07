# Why is `any` labeled a "type safety hole," and why is `unknown` the safer choice for handling unpredictable data? Explain the concept of `type narrowing`.

## Introduction

TypeScript helps developers write safer and more reliable code by checking types during development. However, using the `any` type can remove these protections. In contrast, `unknown` provides flexibility while maintaining type safety.

## What is `any`?

The `any` type disables TypeScript checking.

```ts
let value: any = "Hello";
value = 10;
value.toUpperCase();
```

The code above may cause runtime errors because TypeScript does not check the type.

## Problems with `any`

- Removes type safety
- Causes runtime bugs
- Makes code harder to maintain
- Reduces IDE support

Because of this, `any` is called a “type safety hole”.

## What is `unknown`?

The `unknown` type is safer because TypeScript forces developers to check the type before using it.

```ts
let value: unknown = "Hello";

if (typeof value === "string") {
  console.log(value.toUpperCase());
}
```

## Type Narrowing

Type narrowing means checking a variable’s type before using it.

```ts
function printValue(value: unknown) {
  if (typeof value === "number") {
    return value.toFixed(2);
  }

  return "Not a number";
}
```

Here, TypeScript understands the value type after checking.

## Conclusion

While `any` removes all type checking, `unknown` keeps applications safer and more maintainable. Developers should prefer `unknown` when handling unpredictable data.
