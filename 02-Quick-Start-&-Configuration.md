Afer you have successfully integrated LinaGX into your project, include the header:

`#include "LinaGX/LinaGX.hpp"`

Before everything else, setup the LinaGX configuration once:

```cpp
LinaGX::Config.api             = BackendAPI::Vulkan;
LinaGX::Config.gpu             = PreferredGPUType::Discrete;
LinaGX::Config.framesInFlight  = FRAMES_IN_FLIGHT;
LinaGX::Config.backbufferCount = BACK_BUFFER;
LinaGX::Config.gpuLimits       = {};
LinaGX::Config.logLevel        = LogLevel::Verbose;
LinaGX::Config.errorCallback   = LogError;
LinaGX::Config.infoCallback    = LogInfo;
```

LinaGX::Config structure allows you to customize runtime behaviour and define the initial state. Configuration also allows you to setup GPU limits, and backend specific features. Check out the source code (CommonGfx.hpp) for more details.

After you are done with the configuration, create a LinaGX instance:

```cpp
LinaGX::Instance* m_lgx = new LinaGX::Instance();
m_lgx->Initialize();
```

**Do not** modify anything from the configuration after you have created a LinaGX instance.

Now all you need in order to start rendering is done, use the instance to perform graphics operations, and deallocate it before terminating your application.

```cpp
delete m_lgx;
```