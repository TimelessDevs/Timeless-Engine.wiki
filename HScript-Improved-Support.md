# HScript Improved Support

Technical reference documentation regarding the backend script parsing layer, bytecode compilation, and structure execution.

## Overview

The engine utilizes the **hscript-improved** core layer backend fork derived from the Codename Engine workspace. Unlike standard interpreted Haxe setups, this framework allows scripts to compile heavy object infrastructures, custom class metadata types, and run pre-compiled bytecode packages directly at runtime.

### Supported File Extensions
* **`.hx`** — Standard text-based Haxe language scripts compiled dynamically during state initialization hooks.
* **`.hxc`** — High-security compiled bytecode asset frames. These files are processed directly by the virtual machine parser, providing protection against source code inspection.

### Bound Variables
The following global asset references are injected directly into the script execution scope upon initialization:

* `boyfriend` (Character) — The playable character instance link.
* `dad` (Character) — The opponent script mapping anchor.
* `gf` (Character) — The background companion layer target.
* `health` (Float) — Current song health balance state tracker (Ranges from `0.0` to `2.0`).
* `game` (PlayState) — Direct state accessor handling core logic methods.

### Structural Performance Comparison

| Feature Feature | Standard HScript | HScript Improved (Codename Fork) |
| :--- | :--- | :--- |
| Parsing Engine | Abstract Syntax Trees | Advanced Bytecode Compilation (`.hxc`) |
| Strict Variable Types | Unsupported / Slow | Supported via static compiler hooks |
| Metadata Processing | Missing | Supported via structural reflection loops |
| Execution Speed | Baseline runtime speed | Maximum optimization layout |
