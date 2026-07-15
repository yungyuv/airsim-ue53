# Colosseum AirSim — UE 5.3.2 Build Setup

This fork is patched to build cleanly against **Unreal Engine 5.3.2** using
**Visual Studio 2022**. It's based on the Colosseum `v2.2.0` tag with one
additional fix (see below). Follow this exactly — the versions matter more
than you'd expect.

## Required versions (don't substitute)

| Component | Version |
|---|---|
| Unreal Engine | **5.3.2** (install via Epic Games Launcher) |
| Visual Studio 2022 | Any edition, with **Desktop development with C++** workload |
| MSVC toolset | **v143 - VS 2022 C++ x64/x86 build tools (14.38)** — install this *alongside* whatever newer toolset VS Installer gives you by default |
| Windows SDK | 10.0.19041.0 (or whatever your `build.cmd` is pinned to) |

## Why the toolset pin matters

UE 5.3's engine source doesn't compile cleanly against MSVC's newer
14.4x toolsets (C++20 preprocessor changes break rpclib's msgpack macros,
plus a deprecated-lambda-capture error). If you only have the latest VS2022
toolset installed, you'll hit build errors like:

```
pasting 'MSGPACK_PP_TUPLE_TO_SEQ_O_1' and '(' does not result in a valid preprocessing token
```

**Fix:** install the older 14.38 toolset side-by-side (VS Installer →
Modify → Individual Components → search "MSVC v143" → check the
**14.38** version), then force Unreal to use it via:

`%APPDATA%\Unreal Engine\UnrealBuildTool\BuildConfiguration.xml`:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Configuration xmlns="https://www.unrealengine.com/BuildConfiguration">
  <WindowsPlatform>
    <CompilerVersion>14.38.33130</CompilerVersion>
  </WindowsPlatform>
</Configuration>
```
(Adjust the version number to match whatever exact 14.38.x sub-version
you have installed — check `VC\Tools\MSVC\` for the exact folder name.)

## The Cpp17 fix in this repo

`Unreal/Plugins/AirSim/Source/AirSim.Build.cs` has this line added to the
constructor:
```csharp
CppStandard = CppStandardVersion.Cpp17;
```
Without it, the plugin defaults to C++20 mode even when UBT compiles the
rest of the project under the 14.38 toolset, causing the same msgpack
macro errors. This line is required, not optional.

## Build steps

1. **Clone this repo**, then open **x64 Native Tools Command Prompt for
   VS 2022** (make sure this session actually gets the 14.38 toolset — see
   note below).

2. **Pin the session to 14.38 explicitly** before building anything:
   ```
   "C:\Program Files\Microsoft Visual Studio\2022\<Edition>\VC\Auxiliary\Build\vcvars64.bat" -vcvars_ver=14.38
   ```
   Verify with `cl` — it should report `19.38.xxxxx`, not `19.44.x`.

3. **Init submodules:**
   ```
   git submodule update --init --recursive
   ```

4. **Run the build script:**
   ```
   build.cmd
   ```
   This builds rpclib, AirLib, and MavLinkCom, and syncs the AirSim plugin
   into every environment under `Unreal/Environments/`.

5. **Generate Unreal project files** for whichever environment you're
   using (example: Blocks):
   ```
   cd Unreal\Environments\Blocks
   "<path to your UE_5.3 install>\Engine\Binaries\Win64\UnrealVersionSelector.exe" /projectfiles "Blocks.uproject"
   ```

6. **Open and build the `.sln`** in Visual Studio:
   - Solution Configuration: **Development Editor**
   - Solution Platform: **x64**
   - Set the environment project (e.g. `Blocks`) as Startup Project
   - Ctrl+Shift+B

7. **Launch**: double-click the `.uproject` file directly, then press
   **Play** in the Unreal Editor. Pick a vehicle (car/drone) if prompted.

## Common pitfalls we hit building this

- **Don't edit the plugin copy inside `Unreal/Environments/<Env>/Plugins/AirSim/`**
  — edit the master copy at `Unreal/Plugins/AirSim/Source/`, then either
  re-run `build.cmd` or manually copy the changed file across. `build.cmd`'s
  final step overwrites each environment's plugin folder from the master,
  silently reverting environment-local edits.
- **If you delete `Intermediate`/`Binaries` to force a clean rebuild**, you
  must regenerate project files (step 5) before Visual Studio can build
  again — it'll otherwise show `MSB4025: project file could not be loaded`.
- **If rpclib/MavLinkCom were built under a different MSVC toolset** than
  what UBT later links against, you'll get linker errors like
  `unresolved external symbol _Thrd_sleep_for`. Rebuild `build.cmd` under
  the same pinned 14.38 session UBT uses.
- **Windows SDK version selection**: if you have multiple SDKs installed
  and hit `LINK : fatal error LNK1104: cannot open file 'ucrtd.lib'`, it's
  usually a broken MSBuild SDK-path resolution rather than a missing file
  — switching CMake's rpclib generator to `-G "Ninja Multi-Config"` sidesteps
  it entirely by not routing through MSBuild's SDK auto-detection.

## Questions

Ping [your name] before re-running a fresh install from scratch — several
of the above issues took real time to diagnose and the fixes above should
save you from repeating that.
