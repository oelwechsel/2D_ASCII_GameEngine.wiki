# Project Setup & Development Guide

This guide explains how to create and start developing a new project based on the **@venture** template.  
Follow each step carefully for a smooth setup.

---

## 1. Duplicate the Project Section

1. **Open** the `premake5.lua` file in your project root.  
2. **Find** the **first game section** for `@venture`.  
3. **Duplicate** the entire section.  
4. **Replace** every occurrence of `@venture` with your new project name:
   - **Project Name**  
   - **Location**  
   - `generateScriptIncludes()` reference  

---

## 2. Update Workspace & Engine Section

1. **Scroll up** to the **Workspace & Engine** section.  
2. **Duplicate** all `@venture` post-build commands.  
3. **Rename** them with your new project name.

---

## 3. Generate Visual Studio Files

1. **Go back** to the Windows Explorer **root folder**.  
2. **Double-click** `GenerateProjects.bat`.  
3. **Reload** the project in Visual Studio.

---

## 4. Set Up Internal Files

1. **Delete** the `_internal` folder in your new project’s `src` folder.  
2. **Copy** the `_internal` folder from the `@venture` project into your own `src` folder.  
3. **Navigate** to `_internal/customizables/Consoles/` and delete:
   - `FightConsole.h`  
   - `FightConsole.cpp`  

---

## 5. Adjust `main.cpp`

1. **Open** `_internal/main.cpp`.  
2. **Comment out** this line (around line 33):

   ```cpp
   Flux::ImGuiWrapper::LoadCustomFont("src/res/SourceCodePro-Regular.ttf", 16.0f, "ˉ");
   ```
---

## 6. Create Project Folders
Inside your project’s src folder, create:
- `res` folder
- `Scripts` folder

---

## 7. Copy Template Scripts
1. From `@venture/src/Scripts`, copy the `Template` folder into your project’s new `Scripts` folder.
2. Open your copied `Template` folder and then the Template Script file.
3. Comment out this line (around line 64):
   ```cpp
   REGISTER_SCRIPT(TemplateScript);
   ```

---

## 8. Regenerate Project Files
In Windows Explorer, run `GenerateProjects.bat` again.

---

## 9. Set Startup Project in Visual Studio
1. **Open** Visual Studio.
2. **Right-click** your new project in **Solution Explorer**.
3. Select **"Set as Startup Project"**.

---

## 10. Build & Run
1. Choose your build configuration (**Debug** or **Release**).
2. Click the **Visual Studio Debugger** button or **build directly**.
3. Your .exe will appear inside:
```python
   bin/Debug_Windows.../
   ```

---

# Continue Development
To develop your project further:
1. **Copy** the Template Script inside your Scripts folder.
2. **Rename** it in Windows to match your class name.
3. **Register** your new script in code.
4. Add your game logic using the predefined override functions or create ur own:
- `Start()` —> called once when the script is initialized
- `Update()` —> called every frame
- `OnImGuiRender()` —> for custom ImGui UI elements
- `OnDestroy()` —> cleanup before the script is removed

You can create multiple scripts this way to organize your project’s behavior.

✅ Done! You now have a fully working project and can start adding features.
