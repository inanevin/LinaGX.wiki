Rendering workflow with LinaGX is fairly straightforward. After you have an initialized LinaGX::Instance, your render loop should look like this:

```cpp

m_lgx->StartFrame();

// Submit Work
// Present

m_lgx->EndFrame();

```

You record graphics commands and submit the work inside `StartFrame()` and `EndFrame()` calls. These calls are obligatory and are responsible for waiting on GPU work for the current frame-in-flight, acquiring images and in general managing the work synchronization. 

When working on resources, such as deleting textures, recreating buffers and swapchains etc. you will want to make sure all the in-flight work on GPU has finished executing. For such cases, use:

```cpp
m_lgx->Join();
```

which will effectively wait on the CPU for all submitted GPU work to be completed.