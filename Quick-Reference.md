### How to render everything

Step 1. Create Resources
```cpp
shader = createShader({
    shaderType,
    srcAddress,
    srcSizeInBytes
    });

buffer = createBuffer({
    usage,
    dataAddress,
    dataSize
    });

texture = createTexture({
    width,
    height,
    format,
    dataAddress,
    dataSize,
    samplerMode,
    addressMode,
    textureType,
    depthLayers
    });

window = createWindow({
    width,
    height,
    presentMode,
    frameBufferCount
    });

renderPass = createRenderPass({
    {vertexShader, fragmentShader} /* or {computeShader}*/,
    window /* or texture */,
    clearOperations,
    /*RasterizerConfig*/
    {
        frontFace,
        cullMode,
        polygonMode
    },
    /*PerPixelOperations*/
    {
        depthCompareOperation,
        blendingEnabled,
        srcBlendFactor,
        dstBlendFactor,
        srcAlphaBlendFactor,
        dstAlphaBlendFactor,
    },
    /*InputLayout*/
    {{
        /*SetLayouts*/
        {bindingType_S0_B0, bindingType_S0_B1},
        {bindingType_S1_B0}
        /*{ ... }*/
    }},
    /*VertexLayout*/
    {
        sizeof(Vertex),
        {
            {offsetof(Vertex, attribute_1), format_1},
            {offsetof(Vertex, attribute_2), format_2}
            /*{ ... }*/
        }
    }
    });

inputSet = createInputSet({
    targetRenderPass,
    setIndex,
    /*Bindings*/
    {
        {bufferOrTexture_0, bindingIndex_0},
        {bufferOrTexture_1, bindingIndex_1}
        /*{ ... }*/
    }
    });
```

Step 2. RecordCommands
```cpp
beginCommandBuffer(cmdBuffer);

bindVertexBuffer(vertexBuffer);
bindIndexBuffer(indexBuffer);

setRenderPass(renderPass, nextFrame(window) /* or 0, if rendering to texture*/);
bindInputSet(inputSet);

draw(vertexCount, firstVertex, instanceCount, firstInstance);
drawIndexed(indexCount, firstIndex, vertexOffset, instanceCount, firstInstance);
/*compute shader*/
dispatch(groupCountX, groupCountY, groupCountZ);

cmdBuffer = endCommandBuffer();
```

Step 3. Execute, present, update and repeat
```cpp
execute(cmdBuffer);
present(window);
updateBuffer(buffer, dataAddress, dataSize, offset);
/* Repeat until satisfied */
```

Simple window loop
```cpp
while(!Interface::windowShouldClose(window)){
    Interface::nextFrame(window);
    recordCommands();
    executeCommands();
    Interface::present(window);
}
```