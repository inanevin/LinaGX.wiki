This section will briefly explain and show examples of creating swapchains and variety of other resources using LinaGX.

Throughout LinaGX API, whenever you come accross `m_lgx->CreateXXX`, there is very high-likely an equivalent `m_lgx->DestroyXXX` function. Please be advised that you are responsible for cleaning up your resources.

## Swapchains

```cpp
m_swapchain = m_lgx->CreateSwapchain({
    .format       = Format::B8G8R8A8_SRGB,
    .x            = 0,
    .y            = 0,
    .width        = m_windowX,
    .height       = m_windowY,
    .window       = m_window->GetWindowHandle(),
    .osHandle     = m_window->GetOSHandle(),
    .isFullscreen = false,
    .vsyncStyle   = {VKVsync::None, DXVsync::None},
});
```

You should create a swapchain per-application window. If you want to recreate a swapchain for window resize, do not destroy it, but use RecreateSwapchain method:

```cpp
SwapchainRecreateDesc resizeDesc = {
    .swapchain    = m_swapchain,
    .width        = w,
    .height       = h,
    .isFullscreen = w == monitor.x && h == monitor.y,
};

m_lgx->RecreateSwapchain(resizeDesc);
```

## Resources

```cpp
LinaGX::ResourceDesc matDataResource = {
    .size          = sizeof(GPUMaterialData),
    .typeHintFlags = LinaGX::TH_ConstantBuffer,
    .heapType      = LinaGX::ResourceHeap::StagingHeap,
    .debugName     = "Material Data Staging",
};
uint32 myResource = m_lgx->CreateResource(matDataResource);
```

Creating resources are straight-forward, you could create them on CPU, GPU or CPU visible GPU memory. Use type hint flags to hint LinaGX about the type of the resource.

```cpp
uint8* mapping = nullptr;
m_lgx->MapResource(myResource, mapping);
std::memcpy(mapping, &mat.gpuMat, sizeof(GPUMaterialData));
```

After creating a resource, you could easily map it on a cpu pointer. You don't have to Unmap(), when resources are destroyed they will effectively be unmapped.
