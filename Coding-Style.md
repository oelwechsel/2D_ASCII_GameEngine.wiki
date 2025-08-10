# Coding Style Guide

This document outlines the conventions used in this project to ensure readable, consistent, and maintainable code.

---

## General Principles

- Keep code readable and simple
- Prefer clarity over cleverness
- Reuse logic instead of duplicating
- Avoid magic numbers or strings

---

##  Naming Conventions

|  @  | Element             | Convention                         | Example                   |
|-----|---------------------|------------------------------------|---------------------------|
|  0  | Variables           | `camelCase`                        | `playerScore`             |
|  1  | Constants, Makros   | `UPPER_SNAKE_CASE`                 | `FX_PLATFORM_WINDOWS`     |
|  2  | Functions           | `PascalCase`                        | `CreateApplication()`     |
|  3  | Classes/Types       | `PascalCase`                       | `GameEngine`              |
|  4  | Enums               |  prefixes: `e_` + `PascalCase`     | `e_GameState`             |
|  5  | membervariables     |  prefixes: `m_` + `PascalCase`      | `m_Position`              |
|  6  | Function parameters |  prefixes: `_`  + `camelCase`      | `_deltaTime`              |



---

## Formatting Rules

- 4 spaces per indent (no tabs)
- Max line length: 100 chars
- Curly braces on different line
  ```js
  if (condition) 
  {
      // ...
  }

## Best Practices

- Using `const` wherever possible for parameters, return values, and member variables
- Avoiding `raw pointers`, prefer `std::unique_ptr` or `std::shared_ptr` when ownership is required.
- Using `#pragma once` or proper header guards in all `.h` files.
- Avoiding "God classes" –> split large systems into focused managers (e.g., `InputManager`, `AudioManager`).
- Engine code should not access game code directly – instead using interfaces, events, or callbacks.
- Marking quick comments with consistent tags:

```js
// TODO: Use proper physics-based collision
// FIXME: Memory leak when unloading scenes
// HACK: Temporary workaround for input lag
```

-  Avoiding code duplication –> extract common logic into helper functions.
-  Never leaving empty if, catch, or other control blocks.
-  Always logging potential errors to aid debugging and traceability:

```js
if (...)
{
    FX_CORE_WARN("This is a Warning"); // Engine Logger
    FX_INFO("This is a Info"); // Application, Client Logger
}
```

