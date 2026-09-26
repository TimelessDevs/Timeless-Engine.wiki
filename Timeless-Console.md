# Runtime Debug Console Documentation

The interactive development terminal dashboard is a premium feature designed for real-time playtesting, value tweaking, and live script execution. 

## How to Access

* **PC (Windows/Linux/Mac):** Press the **`TAB`** key at any point during gameplay.
* **Mobile (Android/iOS):** Open the Pause Menu and select the custom **`Console`** toggle option.

*Note: Opening the console layer instantly pauses the song timeline, audio streams, and vocal stems concurrently. Closing the console automatically resumes playback.*

---

## Command Reference Registry

### System & Core Environment

#### `clear`
* **Description:** Completely flushes the visible command history log buffer inside the dashboard viewport window.
* **Syntax:** 
  ```text
  clear
  ```

#### `timescale [value]`
* **Description:** Stretches or compacts the global game speed factor multiplier dynamically. Ideal for slowing down songs to test precision note hit windows or fast animation frames.
* **Syntax:** 
  ```text
  timescale 0.5
  ```
  *(Runs the entire game engine at 50% speed. Use `timescale 1` to restore normal tracking).*

---

### Health Balance & Damage Modifiers

#### `hp [value]` / `health [value]`
* **Description:** Forcefully overwrites the current health bar value. The engine tracking scale strictly bounds this parameter between `0.0` (Instant Death) and `2.0` (Maximum Health).
* **Syntax:** 
  ```text
  hp 2.0
  ```

#### `hpgain [value]`
* **Description:** Globally re-scales the note hit health recovery multiplier constant applied whenever a note triggers a successful hit.
* **Syntax:** 
  ```text
  hpgain 0.05
  ```

#### `hploss [value]`
* **Description:** Overrides the penalty value subtracted directly from the health bar array whenever a note is missed or dropped.
* **Syntax:** 
  ```text
  hploss 2.0
  ```
  *(Triggers a hardware Sudden Death where a single note miss results in a game over).*

---

### Gameplay & Live Note Speed Tweaks

#### `ammo [value]`
* **Description:** Overwrites the current active ammunition clip value layout registered inside the bullets memory array.
* **Syntax:** 
  ```text
  ammo 999
  ```
  *(Locks the combat subsystem into an infinite machine-gun spam state).*

#### `speed [value]` / `scrollspeed [value]`
* **Description:** Instantly overrides the scroll velocity (`scrollSpeed`) vectors across all unspawned notes and active scrolling strum groups on screen mid-song.
* **Syntax:** 
  ```text
  speed 4.0
  ```

---

### Graphics & Live HScript Injection Engine

#### `shader [file_name] [camera_target]`
* **Description:** Dynamically fetches, compiles, and injects a custom fragment shader file asset from your current mod directory, binding the shader filter overlay to the designated camera view stack. Valid targets include `camGame` and `camHUD`. Defaults to `camGame` if omitted.
* **Syntax:** 
  ```text
  shader file_YFfDuS camHUD
  ```
  *(Compiles your custom CRT screen filter and applies it strictly over the note interface layers without blurring the characters).*

#### `script [haxe_code_string]`
* **Description:** High-utility developer tool. Transmits raw string code straight into the native Iris interpreter parsing engine instance for instant runtime code execution inside the frozen state memory loop.
* **Syntax:** 
  ```text
  script boyfriend.scale.set(2, 2);
  ```
  *(Instantly updates your active character sprite scale assets to 200% thickness on the fly).*
