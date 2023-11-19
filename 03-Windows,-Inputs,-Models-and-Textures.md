### Windowing

LinaGX provides windowing and input capabilities if you want to quickly get up to speed with a project from scratch. Both APIs are accessed from LinaGX::Instance object:

```cpp
LinaGX::WindowManager& wm = m_lgx->GetWindowManager();
wm.CreateApplicationWindow(..);
wm.DestroyApplicationWindow(..);

LinaGX::Window* window = wm.GetWindow(..);

```
Window API is an extensive and powerful API, enabling you to customize the window style and behaviour almost to the full extent of native OS capabilities. You could confine mouse, hide/show, change styles, make transparent windows, query monitor info and do many more. Check out the `Window.hpp` file for documented API details.

### Input

Similar to Window API, you can use the Input API to query input state:

```cpp

#include "LinaGX/Core/InputMappings.hpp"

if (m_controlsEnabled && m_lgx->GetInput().GetKey(LINAGX_KEY_ESCAPE))
{
    m_controlsEnabled = false;
    m_mainWindow->SetMouseVisible(true);
    m_mainWindow->FreeMouse();
}

if (m_lgx->GetInput().GetMouseButton(LINAGX_MOUSE_0) && !m_controlsEnabled)
{
    m_mainWindow->SetMouseVisible(false);
    m_mainWindow->ConfineMouseToCenter();
    m_controlsEnabled = true;
}

```

Input API, apart from providing classic polling functionality like GetKey, GetKeyDown, GetKeyUp, it also provides some utilities for character and text parsing, getting character masks, keycodes, querying control states etc. Check out `Input.hpp` file for documented API details.

### Important Note

If you are using Window or Input APIs, you are responsible for pumping operating system events. This responsibility is delegated to the user for full control over user's own application loop. For example, on Windows you can pump OS messages via:

```cpp
MSG msg    = {0};
msg.wParam = 0;
while (PeekMessage(&msg, NULL, 0, 0, PM_REMOVE))
{
    TranslateMessage(&msg);
    DispatchMessage(&msg);
}
```

Additionally, you need to make sure that every tick in your application you call:

```cpp
m_lgx->TickWindowSystem();
```

**after pumping OS messages**, which will poll input state and update windows. This is obligatory in order to have a responsive and functional window/input capabilities.

### Models and Textures

LinaGX provides couple wrapper functions around stbi_image that enables you to load textures, generate mipmaps on the CPU and load GLTF models using tinygltf.

```cpp
LinaGX::TextureBuffer outData;
LinaGX::LoadImageFromFile("Resources/Textures/test.png", outData, ImageChannelMask::RGBA);
```

```cpp
LinaGX::ModelData skyDomeData, foxLoungeData, foxData = {};
LinaGX::LoadGLTFBinary("Resources/Models/SkyCube/SkyCube.glb", skyDomeData);
LinaGX::LoadGLTFBinary("Resources/Models/FoxLounge/FoxLounge.glb", foxLoungeData);
LinaGX::LoadGLTFBinary("Resources/Models/Fox/Fox.glb", foxData);
```

Check out `ModelUtility.hpp` and `ImageUtility.hpp` files for documented API details.