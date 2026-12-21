# TypeScript & OOP Problem Solving

Focused solutions to core TypeScript and object-oriented programming problems, written with explicit types, plus two short articles explaining key concepts.

## Solutions

All code is in [`src/solutions.ts`](./src/solutions.ts).

| Function / Class | What it does | Concepts |
|---|---|---|
| `multiplyValue` | Multiplies a number, doubling it by default | Optional parameters |
| `processInput` | Transforms a value based on its type | Union types, type narrowing |
| `formatCoordinate` | Formats a location string | Readonly tuples, destructuring |
| `concatenateArrays` | Merges any number of arrays | Generics, rest parameters |
| `getPopularCourses` | Filters published, popular courses | Interfaces, array filtering |
| `pluckValues` | Extracts one property from each item | `keyof`, indexed access types |
| `Employee`, `Manager` | Models employees and managers | Inheritance, access modifiers |
| `validateAgeAsync` | Validates age asynchronously | Promises, error handling |

## Articles

- [Type Aliases vs Interfaces & Type Narrowing](https://github.com/asikforge/typescript-oop-problem-solving/tree/main/typescript-oop-problem-solving/docs)

- [Solution.ts](https://github.com/asikforge/typescript-oop-problem-solving/tree/main/typescript-oop-problem-solving/src)


## Getting Started

```bash
git clone https://github.com/asikforge/typescript-oop-problem-solving.git
cd typescript-oop-problem-solving
npm install
npm run typecheck
```

## Project Structure

```text
├── src/solutions.ts
├── docs/
│   ├── type-narrowing.md
│   └── type-vs-interface.md
├── package.json
└── tsconfig.json
```

## Author

**Md. Asik** · [@asikforge](https://github.com/asikforge)
