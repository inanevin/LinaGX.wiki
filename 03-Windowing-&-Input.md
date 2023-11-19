LinaGX provides windowing and input capabilities if you want to quickly get up to speed with a project from scratch. Both APIs are accessed from LinaGX::Instance object:

```cpp
LinaGX::WindowManager& wm = m_lgx->GetWindowManager();
wm.CreateApplicationWindow(..);
wm.DestroyApplicationWindow(..);

LinaGX::Window* window = wm.GetWindow(..);

```
Window API is an extensive and powerful API, enabling you to customize the window style and behaviour almost to the full extent of native OS capabilities. You could confine mouse, hide/show, change styles, make transparent windows, query monitor info and do many more. Check out the Window.hpp file for documented API details.

Similar to Window API, you can use the Input API to query input state:

```cpp
LinaGX::Input& input = m_lgx->GetInput();
```

Input API, apart from providing classic polling functionality like GetKey, GetKeyDown, GetKeyUp, it also provides some utilities for character and text parsing, getting character masks, keycodes, querying control states etc. Check out Input.hpp file for documented API details.
