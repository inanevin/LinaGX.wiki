LinaGX allows you to cross-compile GLSL shaders for all supported backends. 

In order to create a pipeline, first you need to compile your shaders:

```cpp
const std::string                         vtxShader  = LinaGX::ReadFileContentsAsString("Resources/Shaders/vert.glsl");
const std::string                         fragShader = LinaGX::ReadFileContentsAsString("Resources/Shaders/frag.glsl");
ShaderLayout                              outLayout  = {};
ShaderCompileData                         dataVertex = {vtxShader, "Resources/Shaders/Include"};
ShaderCompileData                         dataFrag   = {fragShader, "Resources/Shaders/Include"};
std::unordered_map<ShaderStage, DataBlob> outCompiledBlobs;
_lgx->CompileShader({{ShaderStage::Vertex, dataVertex}, {ShaderStage::Fragment, dataFrag}}, outCompiledBlobs, outLayout);
```

Above code reads a vertex and a fragment shader from file and compiles a shader program into `outCompiledBlobs`. These blobs will be:

- SPIRV for Vulkan
- IdXC blobs for DX12
- MSL text blobs for Metal.

You could serialize these blobs and store them offline to avoid compiling your shaders in runtime. The `outLayout` will have all the reflection information from your shader.

After you have your blob, either compiled as above or read from the disk, you could create a pipeline object using it:

```cpp

ShaderColorAttachment att = ShaderColorAttachment{
    .format          = Format::R8G8B8A8_SRGB,
    .blendAttachment = {},
};

ShaderDepthStencilDesc depthStencilDesc = {
    .depthStencilAttachmentFormat = Format::D32_SFLOAT,
    .depthWrite                   = true,
    .depthTest                    = true,
    .depthCompare                 = CompareOp::Less,
    .stencilEnabled               = false,
};

ShaderDesc shaderDesc = {
    .stages           = {{ShaderStage::Vertex, outCompiledBlobs[ShaderStage::Vertex]}, {ShaderStage::Fragment, outCompiledBlobs[ShaderStage::Fragment]}},
    .colorAttachments = {att},
    .depthStencilDesc = depthStencilDesc,
    .layout           = outLayout,
    .polygonMode      = PolygonMode::Fill,
    .cullMode         = CullMode::Back,
    .frontFace        = FrontFace::CCW,
    .topology         = Topology::TriangleList,
};

_shaderProgramColorPass = _lgx->CreateShader(shaderDesc);

```
Notice that you have to pass a blob per-stage, define color and depth attachments, and provide the shader reflection layout. This will automate the shader pipeline layout (or root signature if you will) creation process.

If you prefer, you could also supply custom pipeline layout and custom vertex inputs for any pipeline object you want to create.

```cpp
uint16 customPL = lgx->CreatePipelineLayout(myPipelineLayoutDesc);

UserDefinedVertexInput vertexInput = {
    .location = 0,
    .offset   = 0,
    .size     = 32,
    .format   = LinaGX::Format::R32G32B32A32_SFLOAT,
};
// Create shader program with vertex & fragment stages.
ShaderDesc shaderDesc = {
    .stages                  = {{ShaderStage::Vertex, outCompiledBlobs[ShaderStage::Vertex]}, {ShaderStage::Fragment, outCompiledBlobs[ShaderStage::Fragment]}},
    .colorAttachments        = colorAttachments,
    .depthStencilDesc        = depthStencilDesc,
    .layout                  = outLayout,
    .polygonMode             = PolygonMode::Fill,
    .cullMode                = cullMode,
    .frontFace               = front,
    .topology                = Topology::TriangleList,
    .useCustomPipelineLayout = useCustomLayout,
    .customPipelineLayout    = customPL,
    .customVertexInputs      = {vertexInput},
    .debugName               = debugName,
};

```