# 🚀 Getting Started with the Current Setup _(subject to change)_

Follow these steps to get your local development environment up and running.

### ✅ Prerequisites

- [Visual Studio 2022](https://visualstudio.microsoft.com/)
- Windows system (for now)

### 🛠 Setup Instructions

1. **Clone the Repository**  
   Download or clone the project locally:  
   ```bash
   git clone https://github.com/your-repo-name.git
   ```
2. **GenerateProjects.bat**  
   Double Click the GenerateProjects.bat in the root project folder, it will build your Solution File for Visual Studio.

3. **.sln**  
   Open the solution file (.sln).

4. **@venture**  
   In the VS-Solution u can find an @venture Project Folder with a @venture.cpp file inside. Double click it.

4. **Game Code**  
   This is the file your first Game Code can appear!
# 

⚠️ Note:
This setup is temporary and will evolve into a more polished engine-to-game workflow.
Expect improvements and automation in future updates.

# 
# Used Frameworks so far:

- [spdlog](https://github.com/gabime/spdlog) -> Logging and string formatting (engine & game logger wrappers)
- [SDL2](https://github.com/libsdl-org/SDL) -> Window creation, keyboard events, and optional audio
- [OpenGl](https://glew.sourceforge.net/) -> Rendering backend

                                             Note: consider replacing GLEW with GLFW
- [ImGui](https://github.com/ocornut/imgui) -> GUI and Docking – even used in-game for unique @venture features

