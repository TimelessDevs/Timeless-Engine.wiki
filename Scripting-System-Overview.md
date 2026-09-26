# Architecture: Universal Scripting system

The engine features a deeply integrated, multi-language execution layer that natively processes scripts across different programming design layouts. This unified backend enables developers to build lightweight visual modifications or heavy object infrastructures using the language framework best suited for the task.

## Supported Core Environments

### 1. Lua Virtual Machine
* **File Target:** `.lua`
* **Execution Style:** Interpreted at runtime via native bindings.
* **Primary Use Case:** Soft-coded gameplay events, custom text box layout triggers, automated stage object movements, and UI transformations.

### 2. HScript Improved (Codename Architecture Fork)
* **File Target:** `.hx` (Source text) and `.hxc` (Compiled bytecode)
* **Execution Style:** Parsed directly into type-safe compiler abstract structures or interpreted via secured machine instructions.
* **Primary Use Case:** Heavy system additions, custom character states, real-time memory optimizations, complex mathematics calculations, and raw file generation.

## Cross-Language Shared Environment Variables

The following data references are consistently injected into both the Lua state and the HScript runtime layers upon song initialization:

| Variable Name | Data Type | Access Permission | Functional Target Description |
| :--- | :--- | :--- | :--- |
| `boyfriend` | Character | Read / Write | Direct link to the player object model instance. |
| `dad` | Character | Read / Write | Anchor mapping reference to the opponent entity. |
| `gf` | Character | Read / Write | Anchor tracking pointer to the companion sprite layer. |
| `health` | Float | Read / Write | Active song health meter configuration (0.0 to 2.0 balance scale). |
| `timelessAmmo` | Int | Read / Write | Bullet balance counter handling Timeless Mode mechanics. |
| `game` | PlayState | Read Only | Root state instance context allowing deep engine method calling. |
