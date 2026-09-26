# Interoperability: runLuaCode Bridge

A specialized bridge built directly into the engine core, enabling HScript frameworks to safely execute native Lua structures on the fly.

## runLuaCode

Usage: `runLuaCode(luaCode:String, ?scriptName:String)`

Passes a text string filled with standard Psych Engine Lua instructions into the active Lua virtual machine environment instance grid. This allows developers to combine the processing speed of Haxe with the massive pre-existing library of custom Lua properties.

### Arguments
* `luaCode` (String) - The text block containing structural Lua events.
* `scriptName` (String, Optional) - Virtual tracking ID tag. Defaults to `"inline_hscript_lua"`.

### Code Example
```haxe
function onStepHit() {
    if (curStep == 64) {
        // Trigger complex HUD elements via direct Lua state injection loops
        runLuaCode("
            makeLuaSprite('flash', '', 0, 0);
            makeGraphic('flash', 1280, 720, 'FFFFFF');
            setObjectCamera('flash', 'other');
            addLuaSprite('flash', true);
            doTweenAlpha('flashOut', 'flash', 0, 1.0, 'linear');
        ");
    }
}
```