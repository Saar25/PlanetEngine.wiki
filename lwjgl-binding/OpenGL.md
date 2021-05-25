# OpenGL binding

This page uses opengl concepts that I assume you already understand  

Opengl objects are saved as int in java code  
it can cause many drawbacks like memory leaks, wrong parameters and unreadable code  
to solve this issue, all opengl objects are wrapped with java classes  

## Buffer Objects

classes are located under package `org.saar.lwjgl.opengl.objects.buffers`  

`BufferObject` is the wrapper classes to opengl buffers that usually created via `GL15.glGenBuffers()`  

### Creation
`BufferObject.create()` - create new BufferObject instance

### Allocating memory
`void allocate(BufferTarget target, long capacity, BufferUsage usage)`  

example: `bufferObject.allocate(BufferTarget.ELEMENT_ARRAY, 6, BufferUsage.STATIC_DRAW)`

### Storing data
`void store(BufferTarget target, long offset, int[] buffer)`  
`void store(BufferTarget target, long offset, float[] buffer)`  
`void store(BufferTarget target, long offset, ByteBuffer buffer)`  
`void store(BufferTarget target, long offset, IntBuffer buffer)`  
`void store(BufferTarget target, long offset, FloatBuffer buffer)`  

example: `bufferObject.store(BufferTarget.ELEMENT_ARRAY, 0, new int[] {0, 1, 2, 0, 2, 3})`

### Binding
`void bind(BufferTarget target)`  
`void unbind(BufferTarget target)`  

example: `bufferObject.bind(BufferTarget.ELEMENT_ARRAY)`

### Deleting
`void delete()`  

## Vertex Array Objects

ReadonlyVao  
IVao  
WriteableVao  
Vao  

## Vertex Buffer Objects

## Shaders Programs

## Frame Buffer Objects

## Textures

## Render Buffers