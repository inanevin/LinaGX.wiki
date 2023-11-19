## Command Streams

Command Streams are the primary objects you would use for recording graphics commands. They are the equivalent of a Command Buffer or a Command List, and hold a bucket of commands while you keep recording them. Flushing the stream happens by closing the stream, which will record the actual underlying API calls for the current backend. Submitting the stream to a specific queue starts the GPU work.

```cpp
LinaGX::CommandStreamDesc desc = {
    .type              = CommandType::Graphics,
    .commandCount      = 1500,
    .totalMemoryLimit  = 24000,
    .auxMemorySize     = 10000,
    .constantBlockSize = 128,
    .debugName         = "Graphics Stream",
};

LinaGX::CommandStream* graphicsStream = m_lgx->CreateCommandStream(desc);
```

Command streams of type Graphics, Transfer or Compute can be created. While creating a stream, you are required to define the maximum number of commands to be allocated, total memory limit, aux memory limit and constant block memory limit for the stream.

## Recording Commands

After the stream is created, recording commands is straightforward:

```cpp
LinaGX::CMDCopyTexture* copyTexture = currentFrame.transferStream->AddCommand<LinaGX::CMDCopyTexture>();
copyTexture->srcTexture             = m_passes[PassType::PS_Lighting].renderTargets[frame].colorAttachments[0].texture;
copyTexture->dstTexture             = m_sceneCubemap;
copyTexture->dstLayer               = i;
copyTexture->srcLayer               = 0;
copyTexture->dstMip                 = 0;
copyTexture->srcMip                 = 0;
```
You use AddCommand function to emplace a command of type T. All commands are prefixed with 'CMD'. After emplacing the command, you get a pointer to the memory where the command was emplaced where you can directly mutate the command parameters.

## Auxiliary Memory

Some commands have parameters as pointers to an allocated memory. However, as the commands are not executed when you emplace them, but when you actually call `m_lgx->CloseCommandStreams()`, it is possible that by the time commands are executed those memory blocks they point to are long gone. This is especially a pitfall when declaring arrays for example on the stack, pointing them within the command, then executing the command way after the function exited. For such cases, commands have an auxiliary memory pool that you can write any data to, defined by the `auxMemorySize` while creating the command stream.

```cpp
LinaGX::CMDCopyBufferToTexture2D* copyTxt = currentFrame.transferStream->AddCommand<LinaGX::CMDCopyBufferToTexture2D>();
copyTxt->destinationSlice                 = 0;
copyTxt->destTexture                      = m_ssaoNoiseTexture;
copyTxt->mipLevels                        = 1;
copyTxt->buffers                          = pfd.transferStream->EmplaceAuxMemory<LinaGX::TextureBuffer>(m_ssaoNoiseBuffer);
```
Here, copyTxt->buffers is a pointer to TextureArray structures (`mipLevels` amount of structures to be read). Since the `m_ssaoNoiseBuffer` object might be cleared after this command is recorded but before it's executed, we emplace it into aux memory pool, which effectively copies the buffers alongside the command stream.

A stream's aux memory pool is cleared whenever that stream is closed.

## Closing Streams

After you are done with a command stream, you can close the stream as such:

```cpp
m_lgx->CloseCommandStreams(&currentFrame.transferStream, 1);
```
This will effectively call the current graphics backend and start recording actual commands.

## Submitting Streams

Submitting a closed command stream will begin the GPU work. It is fairly easy to do so:

```cpp
LinaGX::SubmitDesc transferSubmit = {
    .targetQueue      = m_lgx->GetPrimaryQueue(LinaGX::CommandType::Transfer),
    .streams          = &currentFrame.transferStream,
    .streamCount      = 1,
    .useWait          = false,
    .useSignal        = true,
    .signalCount      = 1,
    .signalSemaphores = &currentFrame.transferSemaphore,
    .signalValues     = &currentFrame.transferSemaphoreValue,
};

m_lgx->SubmitCommandStreams(transferSubmit);
```
This example submits a transfer stream to the primary transfer queue. GPU will not wait for any prior work and begin the transfers immediately, however it will signal a semaphore when the transfers are done. This semaphore can be waited on when submitting a graphics stream.

Check out the `Commands.hpp` file for a list of all available backend commands and documented API details.
