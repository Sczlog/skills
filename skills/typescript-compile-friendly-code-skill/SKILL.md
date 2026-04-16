---
name: typescript-compile-friendly-code-skill
description: Guidelines for writing easy-to-compile TypeScript code with a focus on compile-time performance. Use when working on TypeScript projects, especially when defining types, interfaces, unions, and complex type structures, to ensure faster compilation and avoid common type-checker performance pitfalls.
---

# TypeScript Compile-Friendly Code Skill

This skill provides guidelines for writing TypeScript code that is easy to compile, based on the TypeScript team's compile-time performance recommendations.

Use these rules when writing or reviewing TypeScript type definitions, especially in large codebases or performance-sensitive projects.

## Core Principles

### 1. Prefer Interfaces Over Intersections

Use `interface` and `extends` instead of intersection types (`&`). Interfaces create a single flat object type with better caching, conflict detection, and display behavior.

**Avoid:**
```typescript
type Foo = Bar & Baz & {
    someProp: string;
}
```

**Prefer:**
```typescript
interface Foo extends Bar, Baz {
    someProp: string;
}
```

### 2. Use Type Annotations

Add explicit type annotations, especially return types on exported functions. Named types are more compact than inferred anonymous types, reducing declaration emit overhead and incremental build time.

**Avoid:**
```typescript
export function func() {
    return otherFunc();
}
```

**Prefer:**
```typescript
export function func(): OtherType {
    return otherFunc();
}
```

**Hints this is needed:**
- `.d.ts` emit contains `import("./some/path").SomeType`
- Extremely large types appear in declaration output that were not in source code

### 3. Prefer Base Types Over Unions

Union types require comparing each element. For large unions, this becomes expensive (quadratic complexity for pairwise reductions). Use a base interface with common fields, then extend it with subtypes.

**Avoid:**
```typescript
declare function printSchedule(schedule: WeekdaySchedule | WeekendSchedule);
```

**Prefer:**
```typescript
interface Schedule {
  day: string;
  wake: Time;
  sleep: Time;
}

interface WeekdaySchedule extends Schedule {
  startWork: Time;
  endWork: Time;
}

declare function printSchedule(schedule: Schedule);
```

**Real-world example:** Model DOM elements with a base `HtmlElement` type extended by `DivElement`, `ImgElement`, etc., rather than an exhaustive union.

### 4. Name Complex Types

Extract complex conditional or mapped types into named type aliases. This allows the compiler to cache type relationships instead of recomputing them on every usage.

**Avoid:**
```typescript
interface SomeType<T> {
    foo<U>(x: U):
        U extends TypeA<T> ? ProcessTypeA<U, T> :
        U extends TypeB<T> ? ProcessTypeB<U, T> :
        U extends TypeC<T> ? ProcessTypeC<U, T> :
        U;
}
```

**Prefer:**
```typescript
type FooResult<U, T> =
    U extends TypeA<T> ? ProcessTypeA<U, T> :
    U extends TypeB<T> ? ProcessTypeB<U, T> :
    U extends TypeC<T> ? ProcessTypeC<U, T> :
    U;

interface SomeType<T> {
    foo<U>(x: U): FooResult<U, T>;
}
```

## Quick Checklist

When writing TypeScript code, ask:
- [ ] Can this intersection be an `interface extends`?
- [ ] Should exported functions have explicit return types?
- [ ] Can large unions be replaced by a base type + subtypes?
- [ ] Are complex inline types extracted to named type aliases?
