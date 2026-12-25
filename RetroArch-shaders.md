# RetroArch shaders

A shader changes how a game's picture looks: scanlines and a curved screen like an old TV, a handheld's LCD, or smoother pixels. You can choose the one RetroArch uses for a whole system or for a single game from inside Odyssey Launcher.

The setting shows for systems and games that run in RetroArch. Other emulators have their own.

## Choosing one

- For a system, press **X** on it, then choose **Emulator**, **Shader**.
- For a game, press **X** on it, then choose **Options**, **Shader**.

A game uses its system's shader until you give it its own. To clear a choice, press **Y** (**I** on the keyboard) on the **Shader** row: a game goes back to its system's shader, and a system to RetroArch's own settings.

| Choice | What it does |
|---|---|
| The system's shader | Only for a game: whatever its system uses |
| RetroArch's own settings | The launcher changes nothing, so any shader you saved in RetroArch still applies |
| No shader | A plain picture, even if you saved a shader in RetroArch |
| A named shader | Well-known shaders, with a line about each. Only the ones your RetroArch has are listed |
| Browse all shaders | Every shader in RetroArch's shader folder, including presets you saved there |

The launcher turns the shader on for that launch and puts RetroArch's setting back when the game ends. A shader you choose here wins over the ones saved in RetroArch for a core, a folder or a game.

## Getting more shaders

The launcher has no shaders of its own. If the list says none were found, open RetroArch and choose **Main Menu**, **Online Updater**, then **Update Slang Shaders** or **Update GLSL Shaders**, depending on your video driver.

## The video driver

RetroArch's video driver decides which kind of shader it can use. The launcher reads the driver and lists only the kind that works.

| Video driver | Shaders |
|---|---|
| `d3d10`, `d3d11`, `d3d12`, `vulkan`, `glcore`, `metal` | Slang (`.slangp`) |
| `gl` | GLSL (`.glslp`), an older and smaller set |

With `gl`, a core that needs `glcore` or Vulkan makes RetroArch change driver for that game, and the shader is skipped. If you use `gl`, `glcore` or `vulkan` gives you more shaders and avoids this. Change it in RetroArch under **Settings**, **Drivers**, **Video**, restart RetroArch, then choose your shaders again in the launcher.

## If a shader doesn't show

- You changed RetroArch's video driver after choosing the shader. Choose it again.
- The shader's file was removed or renamed. The game starts without it, and the launcher's log says so.
- RetroArch has an override file for that core or game which turns shaders off or sets another video driver. Overrides win over the launcher's choice.

## In systems.toml

A system's shader is its path in RetroArch's shader folder, or `"none"`:

```toml
[systems.megadrive]
shader = "shaders_slang/crt/crt-geom.slangp"
```
