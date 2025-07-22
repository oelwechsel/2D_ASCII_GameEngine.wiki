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

```
bool Application::OnWindowClose(WindowCloseEvent& e)
{
	m_Running = false;
	return true;
}
```

# Input

Core

IScript

Layer

LayerStack

Log

MouseButtonCodes/KeyCodes

ScriptManagerLayer

ScriptRegistry

Window

Flux

fxpch

ImGuiLayer

ImGuiWrapper

Event

KeyEvent/MouseEvent/ApplicationEvent