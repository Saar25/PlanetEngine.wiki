# OpenGL binding

Opengl objects are saved as int in java code  
it can cause many drawbacks like memory leaks, wrong parameters and unreadable code  
to solve this issue, all opengl objects are wrapped with java classes  

## Buffer Objects

classes are located under package `org.saar.lwjgl.opengl.objects.buffers`  

`BufferObject` is the wrapper class to opengl buffers that are usually created via `GL15.glGenBuffers()`  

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

## Vertex Buffer Objects

classes are located under package `org.saar.lwjgl.opengl.objects.vbos`  

`Vbo` is a wrapper class to BufferObject that used for drawing vertices

## Vertex Array Objects

classes are located under package `org.saar.lwjgl.opengl.objects.vaos`  

`Vao` is the wrapper class to opengl vertex arrays that are usually created via `GL15.glGenVertexArrays()`  

### Creation
`Vao.create()` - create new Vao instance

### Loading Vbos
`void loadVbo(IVbo buffer, Attribute... attributes)`  

example:
```
Attribute position = Attribute.of(0, 3, DataType.FLOAT, false);
Attribute uvCoord  = Attribute.of(1, 2, DataType.FLOAT, false);
Attribute normal   = Attribute.of(2, 3, DataType.FLOAT, false);
vao.loadVbo(vbo, position, uvCoord, normal)
```

### Enabling and disabling Attributes
`void enableAttributes()`  
`void disableAttributes()`  

### Binding and Deleting
`void bind()`  
`void unbind()`  
`void delete()`  

### Inheritance

`ReadonlyVao` - Allows only read methods like binding and enabling attributes  
`IVao` - Allows deleting the vao, together with ReadonlyVao methods  
`WriteableVao` - Allows loading vbos, together with IVao methods  

## Shaders Programs

## Frame Buffer Objects

## Textures

## Render Buffers