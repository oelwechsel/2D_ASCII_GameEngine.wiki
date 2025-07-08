# 🧾 Coding Style Guide

This document outlines the conventions used in this project to ensure readable, consistent, and maintainable code.

---

## ✍️ General Principles

- ✅ Keep code readable and simple
- 🧠 Prefer clarity over cleverness
- ♻️ Reuse logic instead of duplicating
- 🚫 Avoid magic numbers or strings

---

##  Naming Conventions

| Element           | Convention             | Example                   |
|-------------------|------------------------|---------------------------|
| Variables         | `camelCase`            | `playerScore`             |
| Constants, Makros | `UPPER_SNAKE_CASE`     | `FX_PLATFORM_WINDOWS`     |
| Functions         | `camelCase`            | `CreateApplication()`     |
| Classes/Types     | `PascalCase`           | `GameEngine`              |


---

## 🎨 Formatting Rules

- 4 spaces per indent (no tabs)
- Max line length: 100 chars
- Curly braces on different line
  ```js
  if (condition) 
  {
      // ...
  }
