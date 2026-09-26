# Graphics: Shader Engine API

The Universal Shader Bridge allows graphic rendering filters (GLSL) to be loaded, compiled, and executed dynamically across all supported script types—including raw files, Lua hooks, HScript code, and compiled bytecode blocks.

## Global Methods

### loadShaderFromFile
* **Lua Syntax:** `loadShaderFromFile(name, modFolder)`
* **HScript Syntax:** `ShaderDirector.loadShaderFromFile(name, modFolder)`
* **Description:** Searches the active mod directory or the global fallback asset paths to locate and initialize a standalone fragment shader `.frag` file.

### loadShaderFromSource
* **Lua Syntax:** `loadShaderFromSource(name, glslContent)`
* **HScript Syntax:** `ShaderDirector.loadShaderFromSource(name, glslContent)`
* **Description:** Compiles raw GLSL shader code directly from a string variable inside the script runtime layer. This eliminates file system overhead and prevents deployment crashes on mobile systems.

### applyShaderToCamera
* **Lua Syntax:** `applyShaderToCamera(shaderName, cameraName)`
* **HScript Syntax:** `ShaderDirector.applyShaderToCamera(shaderName, cameraName, game)`
* **Description:** Binds a registered shader instance as a viewport rendering filter layer over a specific engine camera system.

---

## Language Implementation Examples

### 1. Raw GLSL Shader Implementation (`.frag`)
Place your source file directly inside `mods/your-mod/shaders/invert.frag`:
```glsl
#pragma header
void main() {
    vec4 color = flixel_texture2D(bitmap, openfl_TextureCoordv);
    gl_FragColor = vec4(1.0 - color.r, 1.0 - color.g, 1.0 - color.b, color.a);
}
```

### 2. Lua Script Integration (`.lua`)
```lua
function onCreatePost()
    -- Load from physical folder path
    loadShaderFromFile('invert', 'your-mod')
    
    -- Apply shader directly over the gameplay stage layer camera view
    applyShaderToCamera('invert', 'camGame')
end
```

### 3. HScript Inlined Implementation (`.hx` / `.hxc`)
```haxe
var blurCode:String = "
    #pragma header
    void main() {
        vec4 color = flixel_texture2D(bitmap, openfl_TextureCoordv);
        gl_FragColor = vec4(color.rgb * 0.8, color.a);
    }
";

function onCreatePost() {
    // Compile directly from inline string variable source layer
    ShaderDirector.loadShaderFromSource("darkFilter", blurCode);
    
    // Mount processing filter over the User Interface HUD camera
    ShaderDirector.applyShaderToCamera("darkFilter", "camHUD", game);
}
```