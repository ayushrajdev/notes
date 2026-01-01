# Complete TypeScript Guide

## Table of Contents

1. [Getting Started](#getting-started)
2. [Basic Types](#basic-types)
3. [Arrays and Tuples](#arrays-and-tuples)
4. [Functions](#functions)
5. [Interfaces](#interfaces)
6. [Enums](#enums)
7. [Type Aliases](#type-aliases)
8. [Types vs Interfaces](#types-vs-interfaces)
9. [Classes](#classes)
10. [Generics](#generics)
11. [Advanced Type Features](#advanced-type-features)
12. [Type Guards (Type Narrowing)](#type-guards-type-narrowing)
13. [Type Assertion vs Type Casting](#type-assertion-vs-type-casting)
14. [The keyof Operator](#the-keyof-operator)
15. [Index Signatures](#index-signatures)
16. [Utility Types](#utility-types)

---

## Getting Started

TypeScript provides type safety for JavaScript projects.

```bash
# Compile a TypeScript file to JavaScript
tsc app.ts

# Generate TypeScript configuration file
tsc --init
```

**Key Concept:** TypeScript runs at compile-time, not runtime. It converts `.ts` files to `.js` files.

---

## Basic Types

### Number, String, Boolean

```typescript
var a: number = 7;
var b: boolean | string | number = true; // Union type
```

### The `any` Type

Use `any` to avoid TypeScript type checking (not recommended).

```typescript
let variable: any;
// or just declare without initializing
let anotherVariable;
```

### The `unknown` Type

Works like `any` but requires type checking before operations (safer than `any`).

```typescript
let value: unknown;
// Must check type before using
if (typeof value === "string") {
  console.log(value.toUpperCase());
}
```

---

## Arrays and Tuples

### Arrays

```typescript
// Number array
const arr: number[] = [87, 432, 324];

// Heterogeneous array (any type)
const hetroArray: any[] = [1, 2, "3", true];

// Union type array
const array: (number | string | boolean)[] = [1, 23, 4, "ayush"];
```

### Tuples

Fixed-length arrays with specific types at each position.

```typescript
const c: [number, string] = [1, "2"];

// Using type alias
type Pair = [number, number];

// Using interface
interface PairInterface {
  0: number;
  1: number;
}
```

---

## Functions

### Basic Function Syntax

```typescript
function add(a: number, b: number, c?: number): number {
  console.log(a, b, c);
  return a + b + (c || 0);
}

const z = add(1, 2);
```

**Note:** `?` makes a parameter optional.

### Function Types

```typescript
// Using type alias
type Logger = (message: string) => void;

// Using interface
interface LoggerInterface {
  log: (message: string) => void;
}

// With callback
function abcd(
  param: string | number,
  callback: (result: string) => void
): void {}

abcd(5, function (result: string) {
  console.log(result);
});
```

---

## Interfaces

Interfaces define the structure of objects (without implementation).

```typescript
interface Product {
  title: string;
  price: number;
  description: string;
  display: () => void;
}
```

### Interface Declaration Merging

When you declare interfaces with the same name, they merge automatically.

```typescript
interface A {
  prop1: string;
  prop2: number;
}

interface A {
  prop3: boolean;
}

// Merged interface has all properties
var interfaceA: A = {
  prop1: "value1",
  prop2: 2,
  prop3: true,
};
```

### Extending Interfaces

```typescript
interface X {
  a: string;
  b: number;
  c: boolean;
}

interface X {
  f?: string; // Optional property
}

interface Y extends X {
  d: string;
}

const objXandY: Y = {
  a: "value1",
  b: 2,
  c: true,
  d: "value4",
  f: "optional",
};
```

---

## Enums

Enums allow you to define a set of named constants.

```typescript
enum Status {
  Active = "active",
  Inactive = "inactive",
  Pending = "pending",
}

console.log(Status.Pending); // "pending"

enum Direction {
  Up = "UP",
  Down = "DOWN",
  Left = "LEFT",
  Right = "RIGHT",
}

Direction.Down; // "DOWN"
```

---

## Type Aliases

Type aliases help define custom types for variables and functions.

```typescript
// Object type
type ObjType = {
  status: StatusCode;
  code: number;
  data?: string;
};

const obj: ObjType = {
  status: StatusCode.Success,
  code: 200,
  data: "data",
};

// Union types
type NewType = string | number | boolean;

// Custom primitives
type Sankhaya = number;
let num: Sankhaya;

// String arrays
type StringArray = string[];
```

---

## Types vs Interfaces

| Feature | Type | Interface |
|---------|------|-----------|
| **Union Types** | ✅ Supported | ❌ Not supported |
| **Declaration Merging** | ❌ Not possible | ✅ Automatic merging |
| **Extends/Implements** | ✅ Using `&` | ✅ Using `extends` |
| **Primitives** | ✅ Can alias primitives | ❌ Only objects |
| **Best For** | Complex types, unions | Object shapes, OOP |

### Examples

```typescript
// ✅ Type allows unions
type NewType = string | number | boolean;

// ❌ Interface does NOT support unions directly

// ✅ Types for primitives
type Text = string;

// ✅ Interface for arrays
interface NumberArray {
  [index: number]: number;
}

// ✅ Both can define object shapes
type Custom = { a: string };

interface CustomInterface {
  a: string;
}
```

### Type Compatibility

To use types and variables interchangeably:
- They must have the same structure and properties
- Functions must have the same parameters and return type

---

## Classes

Classes define both structure and behavior with method implementations.

```typescript
class Info {
  constructor(public name: string, public age: number) {}

  get Name() {
    return this.name;
  }

  set Name(name: string) {
    this.name = name;
  }

  get Age() {
    return this.age;
  }

  set Age(age: number) {
    this.age = age;
  }
}

const u1 = new Info("Alice", 30);
console.log(u1.Name); // "Alice"
u1.Name = "Bob";
console.log(u1.Name); // "Bob"
```

### Access Modifiers

| Modifier | Description |
|----------|-------------|
| `public` | Accessible from anywhere (default) |
| `private` | Only accessible within the class |
| `protected` | Accessible within class and subclasses |
| `readonly` | Only readable, can't be modified after initialization |

### Key Differences

- **Classes** create new objects with the `new` keyword
- **Interfaces & Types** only define structure, don't create objects
- Classes support full OOP features (inheritance, polymorphism)

---

## Generics

Generics help create reusable components by passing types as parameters.

```typescript
function identity<T, S = string>(arg: T): T {
  return arg;
}

identity<string>("Hello World"); // T is string
identity<number>(123); // T is number
```

**Benefit:** Write once, use with multiple types.

---

## Advanced Type Features

### Type Annotation

Explicitly assigning a type to a variable.

```typescript
let name: string = "Ayush";
let age: number = 25;
```

### Non-null Assertion Operator (`!`)

Tells TypeScript a value cannot be `null` or `undefined`.

```typescript
let v: null | undefined | number;
v = 2;
v!; // TypeScript knows v is definitely a number here
```

---

## Type Guards (Type Narrowing)

Type narrowing helps TypeScript understand the exact type of a variable within a conditional block.

**Simple Definition:** Tell TypeScript what exact type the variable is before using it.

### Using `typeof`

```typescript
function printId(id: number | string) {
  if (typeof id === "string") {
    console.log(id.toUpperCase()); // ✅ TypeScript knows it's a string
  } else {
    console.log(id.toFixed(2)); // ✅ TypeScript knows it's a number
  }
}
```

### Using `instanceof`

```typescript
function logDate(date: Date | string) {
  if (date instanceof Date) {
    console.log(date.getFullYear()); // ✅ Date
  } else {
    console.log(date.toUpperCase()); // ✅ string
  }
}
```

---

## Type Assertion vs Type Casting

### Type Assertion (TypeScript Only)

- Exists only at **compile-time**
- Does NOT change the actual value at runtime
- Just tells TypeScript: "Pretend this value is of this type"
- **Warning:** If you lie, it may cause runtime errors

```typescript
let t: any;
(t as string).toLowerCase();
<string>t.toLowerCase(); // Alternative syntax
```

### Type Casting (Runtime Conversion)

- Exists in many languages (C, Java, etc.)
- Actually **converts** one type into another at runtime
- Example in JavaScript: `Number("123")` or `String(456)`

---

## The keyof Operator

`keyof` takes an object type and produces a union of its keys.

**Note:** It's a TypeScript operator (compile-time only), not JavaScript.

```typescript
type Person = {
  name: string;
  age: number;
  isStudent: boolean;
};

type PersonKeys = keyof Person;
// Equivalent to: "name" | "age" | "isStudent"

let personKey: PersonKeys;
personKey = "name"; // ✅
personKey = "age"; // ✅
personKey = "isStudent"; // ✅
// personKey = "address"; // ❌ Error
```

---

## Index Signatures

Index signatures let you define object shapes when you don't know all property names in advance.

**Simple Definition:** "Any property key of type X must have a value of type Y."

```typescript
type MyType = {
  name: string;
  id: number;
  readonly [key: string]: number | string;
};

// Now MyType can have any number of additional string properties
const obj: MyType = {
  name: "Ayush",
  id: 1,
  country: "India", // ✅ Valid
  age: 25, // ✅ Valid
};
```

**Note:** `readonly` prevents modification and addition of new properties.

---

## Utility Types

Utility types are shortcuts for creating new types from existing ones.

**Important:** They do NOT modify the original type; they create a new derived type.

### 1. `Partial<T>`

Makes all properties optional.

```typescript
type User = {
  id: number;
  name: string;
  age: number;
};

type PartialUser = Partial<User>;
// { id?: number; name?: string; age?: number; }

const u: PartialUser = { name: "Ayush" }; // ✅ Only name provided
```

### 2. `Required<T>`

Opposite of `Partial` — makes all properties mandatory.

```typescript
type UserReq = {
  id?: number;
  name?: string;
};

type StrictUser = Required<UserReq>;
// { id: number; name: string; }
```

### 3. `Readonly<T>`

Makes all properties read-only.

```typescript
type UserReadonly = {
  id: number;
  name: string;
};

const user: Readonly<UserReadonly> = { id: 1, name: "Ayush" };
// user.name = "Raj"; // ❌ Error: Cannot assign to 'name'
```

### 4. `Pick<T, K>`

Picks a subset of properties from a type.

```typescript
type User = {
  id: number;
  name: string;
  age: number;
};

type UserPreview = Pick<User, "id" | "name">;
// { id: number; name: string }
```

### 5. `Omit<T, K>`

Opposite of `Pick` — removes certain keys.

```typescript
type UserPreview2 = Omit<User, "age">;
// { id: number; name: string }
```

### 6. `Exclude<T, U>`

Excludes from `T` all types that are assignable to `U`.

```typescript
type Letters = "a" | "b" | "c";
type WithoutA = Exclude<Letters, "a">;
// "b" | "c"

type Mixed = string | number | boolean;
type NoBoolean = Exclude<Mixed, boolean>;
// string | number
```

### 7. `Extract<T, U>`

Opposite of `Exclude` — keeps only types that match.

```typescript
type Letters = "a" | "b" | "c";
type OnlyA = Extract<Letters, "a">;
// "a"

type Mixed = string | number | boolean;
type OnlyStrings = Extract<Mixed, string>;
// "string"
```

**Note:** `Extract` and `Exclude` work on union types, not object properties directly.

### 8. `NonNullable<T>`

Removes `null` and `undefined`.

```typescript
type T = NonNullable<string | null | undefined>;
// string
```

### 9. `Record<K, T>`

Constructs an object type with keys `K` and values of type `T`.

**Simple Definition:** "An object where each key in K has a value of type T."

```typescript
// Example 1: Basic Record
type Roles = "admin" | "user" | "guest";
type RoleLevels = Record<Roles, number>;

const roleMap: RoleLevels = {
  admin: 1,
  user: 2,
  guest: 3,
};

// Example 2: With Objects
type User = { id: number; name: string };
type UserMap = Record<number, User>;

const users: UserMap = {
  1: { id: 1, name: "Ayush" },
  2: { id: 2, name: "Raj" },
};

// Example 3: With keyof
type User7 = {
  id: number;
  name: string;
  email: string;
};

type BooleanMap = Record<keyof User7, boolean>;
// { id: boolean; name: boolean; email: boolean; }

// Example 4: Nested Records
type Permission = "read" | "write";
type Role = "admin" | "user";

type PermissionsMap = Record<Role, Record<Permission, boolean>>;

const perms: PermissionsMap = {
  admin: { read: true, write: true },
  user: { read: true, write: false },
};
```

---

## Summary Cheat Sheet

| Concept | Purpose | Example |
|---------|---------|---------|
| **Union Types** | Multiple possible types | `string \| number` |
| **Tuples** | Fixed-length typed arrays | `[number, string]` |
| **Enums** | Named constants | `enum Status { Active }` |
| **Interfaces** | Object structure | `interface User { name: string }` |
| **Type Aliases** | Custom types | `type ID = number` |
| **Generics** | Reusable components | `function<T>(arg: T): T` |
| **Type Guards** | Runtime type checking | `typeof x === "string"` |
| **keyof** | Get object keys | `keyof User` |
| **Utility Types** | Transform types | `Partial<T>`, `Pick<T, K>` |

---

**Happy TypeScripting! 🚀**
