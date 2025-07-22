This section explains the differnt engine functions. Not all functions and files are listed (e.g. getter or MouseButtonCodes.h).

# Application

### Application (Constructor)

Initializes the Application instance and sets up the window, layers, and GUI.

Key steps:
* Asserts that only one instance of Application exists (s_Instance is a singleton)
* Creates the main application window and sets the event callback function to OnEvent
* Initializes layers (e.g. ImGuiLayer and ScriptManagerLayer)
* Adds the layers to the layer stack using PushLayer and PushOverlay

```
Application::Application()
{
	FX_CORE_ASSERT(s_Instance, "Application already exists!");
	s_Instance = this;

	m_Window = std::unique_ptr<Window>(Window::Create());
	m_Window->SetEventCallback(BIND_EVENT_FN(OnEvent));

	m_ScriptManagerLayer = new ScriptManagerLayer();
	PushLayer(m_ScriptManagerLayer);

	m_ImGuiLayer = new ImGuiLayer();
	PushOverlay(m_ImGuiLayer);
}
```

### PushLayer

Adds a main (non-overlay) layer to the application.

Functionality:
* Adds the layer to LayerStack
* Calls OnAttach() on the layer (for initialization logic)

```
void Application::PushLayer(Layer* _layer)
{
	m_LayerStack.PushLayer(_layer);
	_layer->OnAttach();
}
```

### PushOverlay

Adds a UI/overlay layer to the application.

Functionality:
* Adds the overlay layer to the Layerstack as an overlay
* Calls OnAttach() on the overlay (for initialization logic)

```
void Application::PushOverlay(Layer* _overlay)
{
	m_LayerStack.PushOverlay(_overlay);
	_overlay->OnAttach();
}
```

### OnEvent
Handles events like window close, input, etc., and dispatches them to layers.

Functionality:
* Uses an EventDispatcher to handle specific events (e.g. WindowCloseEvent)
* Iterates in reverse through the Layerstack (top to bottom) and dispatches the event to each layer until it is handled

```
void Application::OnEvent(Event& _e)
{
	EventDispatcher dispatcher(_e);
	dispatcher.Dispatch<WindowCloseEvent>(BIND_EVENT_FN(OnWindowClose));

	for (auto it = m_LayerStack.end(); it != m_LayerStack.begin();)
	{
		(*--it)->OnEvent(_e);
		if (_e.IsHandled())
			break;
	}
}
```

### Run
Main application loop. Runs every frame until the app is closed.

Functionality:
* Computes delta time (m_DeltaTime) for frame-based timing
* Calls OnUpdate(deltaTime) on all layers for logic updates
* Starts ImGui rendering with Begin()/End(), and calls OnImGuiRender() on each layer for UI rendering
* Updates the window (m_Window->OnUpdate()) — typically swaps buffers and polls events

```
void Application::Run() 
{
	while (m_Running)
	{
		//Delta Time
		float time = GetTime();
		m_DeltaTime = time - lastFrameTime;
		lastFrameTime = time;

		for (Layer* layer : m_LayerStack)
			layer->OnUpdate(m_DeltaTime);

		m_ImGuiLayer->Begin();
		for (Layer* layer : m_LayerStack)
			layer->OnImGuiRender();  //Render all ImGuiWindows
		m_ImGuiLayer->End();

		m_Window->OnUpdate();
	}
}
```

### OnWindowClose

Callback when the window is requested to close (e.g. user clicks the "X" button).

Functionality:
* Sets m_Running to false, which breaks the Run() loop
* Returns true to indicate the event was handled


# Input

Defines the Input system by wrapping around GLFW's input functions (keyboard, mouse) and providing static-like access for the rest of the engine to check input states.

`Input* Input::s_Instance = new Input();`

Implements a singleton pattern and allows code without having to create instances of Input.

### IsKeyPressed/IsMouseButtonPressed
Check if a keyboard key/mouse button is pressed.

```
bool Flux::Input::IsKeyPressed(int _keycode)
{
    auto window = static_cast<GLFWwindow*>(Application::Get().GetWindow().GetNativeWindow());
    auto state = glfwGetKey(window, _keycode);

    return state == GLFW_PRESS || state == GLFW_REPEAT;
}
```

# Core

Core configuration and macro definition file for the Flux Engine. It helps handle platform-specific setup, assertion macros, event system flags, and function binding for events.

### Platform-Specific Export Macro

Defines FLUX_API depending on whether you’re building or using a DLL (on Windows only).

```
#ifdef FX_PLATFORM_WINDOWS
	#ifdef FX_BUILD_DLL
		#define FLUX_API __declspec(dllexport)
	#else
		#define FLUX_API __declspec(dllimport)
	#endif 
#else
	#error Flux Engine is only Supporting Windows!
#endif
```

### Assertion Macros

Defines macros for runtime assertions (for both client and core code).

If FX_ENABLE_ASSERTS is defined, assertions will log an error message (e.g. "Assertion Failed: ...") and call the Visual Studio function that breaks into the debugger.

```
#ifdef FX_ENABLE_ASSERTS
    #define FX_ASSERT(x, ...) {if(!(x)) {FX_ERROR("Assertion Failed: {0}", __VA_ARGS__); __debugbreak();} }
    #define FX_CORE_ASSERT(x, ...) {if(!(x)) {FX_CORE_ERROR("Assertion Failed: {0}", __VA_ARGS__); __debugbreak();} }
#else
    #define FX_ASSERT(x, ...)
    #define FX_CORE_ASSERT(x, ...)
#endif
```

### Bitfield Macro

Used to define bitmask flags -> Allows for bitwise operations to check for multiple event types.

`#define BIT(x) (1 << x)`

### Event Binding Macro

Simplifies binding member functions to event handlers (avoids repeating long std::bind(...) expressions).

`#define FX_BIND_EVENT_FN(fn) std::bind(&fn, this, std::placeholders::_1)`

**Example:**

With macro

`m_Window->SetEventCallback(FX_BIND_EVENT_FN(Application::OnEvent));`

Without macro

`m_Window->SetEventCallback(std::bind(&Application::OnEvent, this, std::placeholders::_1));`

# IScript

Defines a base class interface for scripts. It's designed to be inherited by user-defined scripts that control game object behavior or logic. Some of the functions are pure virtual and have to be implemented by subclasses.

**Functions:**
* Start (Called once when the script starts) (Required)
* Update (Per-frame update logic) (Required)
* OnImGuiRender (Optional ImGui Rendering) (Not required)
* OnEvent (Event handling) (Not required)

# Layer

Defines the abstract base class Layer, which is part of its layering system.

**Functions:**
* OnAttach (Called when the layer is added to the engine, e.g. pushed onto the layer stack)
* OnDetach (Called when the layer is removed)
* OnUpdate (Called every frame)
* OnImGuiRender (Called every frame for ImGui rendering)
* OnEvent (Called when an event is dispatched to the layer)

# LayerStack

Implements the LayerStack class — a container for managing layers and overlays. It is used to control update order, rendering order, and event propagation through the engine’s Layer system. It is essentially a `std::vector<Layer*>`

### PushLayer

Inserts a regular (non-overlay) layer before any overlays.

```
void LayerStack::PushLayer(Layer* _layer) 
{
	m_Layers.emplace(m_Layers.begin() + m_LayerInsertIndex, _layer);
	m_LayerInsertIndex++;
}

```

### PushOverlay

Adds overlays to the end of the list.

```
void LayerStack::PushOverlay(Layer* _overlay)
{
	m_Layers.emplace_back(_overlay);
}

```

### PopLayer/PopOverlay

Finds and removes a layer/overlay.

```
void LayerStack::PopLayer(Layer* _layer)
{
	auto it = std::find(m_Layers.begin(), m_Layers.end(), _layer);
	if (it != m_Layers.end())
	{
		m_Layers.erase(it);
		m_LayerInsertIndex--;
	}
}
```

# Log

Singleton-style utility class that holds two loggers (Core Logger, Client Logger) and logging macros, which are wrappers around spdlog calls.

**Example:**

With macros

`FX_CORE_TRACE("Renderer initialized.");`

Without macros

`::Flux::Log::GetCoreLogger()->trace("Renderer initialized.");`

# ScriptManagerLayer

Specialized engine layer that automatically manages and runs scripts defined by the user (which implement the IScript interface). It does so by using a script registry system, and ties into the engine’s layer and update system.

Copy operations are deleted because unique_ptr cannot be copied. Move operations are enabled, allowing the layer to be moved if needed.

### OnAttach

Called when the layer is added to the LayerStack and queries all scripts from the ScriptRegistry.

Functionality:
* Calls the registered factory function to create the script instance
* Calls Start() on the script
* Adds it to m_ActiveScripts

```
void OnAttach() override
{
    for (const auto& [name, createFn] : ScriptRegistry::Get().GetAllScripts())
    {
        auto script = createFn();
        script->Start();
        m_ActiveScripts.push_back(std::move(script));
    }
}
```

### OnUpdate

Updates all active scripts, passing in deltaTime for frame-based timing.

### OnImGuiRender

Renders ImGui defined by the scripts.

# ScriptRegistry

Centralized registry that enables automatic script discovery, instantiation, and management at runtime.

### CreateScript

Creates a new script instance by name.

```
std::unique_ptr<IScript> CreateScript(const std::string& name)
{
    auto it = m_FactoryMap.find(name);
    if (it != m_FactoryMap.end())
        return it->second();
    return nullptr;
}
```

# To be added

Window

Flux

fxpch

ImGuiLayer

ImGuiWrapper

Event

KeyEvent/MouseEvent/ApplicationEvent