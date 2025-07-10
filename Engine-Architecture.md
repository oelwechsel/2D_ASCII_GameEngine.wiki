# ⚙️ Current Implementation _(Subject to Change)_

This section outlines the current state of the engine and application architecture. Please note that the setup is under active development and is expected to evolve significantly.

---

## 🧩 Project Structure

- **Engine Code** is compiled into a dynamic library (`.dll`)
- **Application Code** (e.g., `@venture`) is compiled into a standalone executable (`.exe`)
- The application **dynamically links** the engine at runtime via a single include header:
  
  ```cpp
  #include "Flux.h"
  ```

---

## 🏗️ Build System

- The project uses **[Premake5](https://premake.github.io/)** to generate Visual Studio project files
- The `GenerateProjects.bat` script invokes `premake5.lua` to:
  - Generate the Visual Studio solution
  - Build the engine `.dll`
  - Automatically copy the engine `.dll` into the build directory of the application

---

## 📦 Dependency Management

- All third-party libraries (e.g., `spdlog`, `SDL2`, `OpenGL`, `ImGui`) are statically linked or embedded into the engine build
- No additional setup is required from the user beyond cloning the repo and running the build script

---

## 🎮 Runtime Architecture

- 🧱 **Custom Event System**:
  - SDL2-based event dispatching (e.g., keyboard, window events)
  - ImGui-specific event forwarding (e.g., UI interactions)
- 📚 **Layer Stack System**:
  - Modular handling of input and rendering via layers
  - Layers can intercept or propagate events

---

## 🔜 Upcoming Features

- **Entity-Component-System (ECS)**:
  - A core architectural shift is planned to enable modular, scalable game object management using ECS principles

---

📌 _This implementation will serve as the foundation for future refactors, performance improvements, and modularization._
