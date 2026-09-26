# runLuaCode

Interoperability functions related to language bridging, inline scripting, and cross-platform Lua virtual machine execution.

## runLuaCode

Usage: `runLuaCode(luaCode:String, ?scriptName:String)`

Executes a raw block of Lua code directly from within a Haxe (`.hx` or `.hxc`) script file. This creates an inline bridge to the native Lua VM runtime layout, allowing developers to execute existing soft-coded scripts or engine properties without modifying internal core engine code.

### Arguments
* `luaCode` (String) - The complete string configuration block of raw Lua script events.
* `scriptName` (String, Optional) - An internal identifier tag for compiling. Defaults to `"inline_hscript_lua"`.

### Code Example
```haxe
function onCreatePost() {
    // Execute native Psych Engine Lua properties from an improved HScript frame
    runLuaCode("
        makeLuaSprite('bgGlow', 'stageGlow', -200, -100);
        setScrollFactor('bgGlow', 0.5, 0.5);
        setObjectOrder('bgGlow', 1);
        addLuaSprite('bgGlow', false);
    ");
}
```
