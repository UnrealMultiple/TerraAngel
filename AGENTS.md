# TerraAngel

TerraAngel is a modern and feature-rich utility client for Terraria.

It decompiles vanilla Terraria for Windows platform, apply `./TerraAngelPatches` to the decompiled source code, and recompile it into cross platform, TNA(our custom fork of FNA) and coreclr based Terraria client.

## Project Architecture

```text
TerraAngel/
├── TerraAngelPatches/                      # Patches applied onto decompiled Terraria, NEVER EDIT MANUALLY, ALWAYS GENERATE WITH `./fast.ps1 -Diff`
├── src/                                    # Generated output (git-ignored)
│   ├── Terraria/                           #   Raw decompilation of vanilla Terraria.exe
│   └── TerraAngel/                         #   Patched copy; (Most of the time you work here)
│       ├── Terraria/                       #     Main TerraAngel client project
│       │   ├── TerraAngel/                 #       Where most of our custom code stays
│       │   └── (other vanilla game files)  #       Edit these on demand
│       ├── ReLogic/                        #     ReLogic's utility project
│       ├── TerraAngel.PluginAPI/           #     Plugin API project
│       └── TerraAngel.Tests/               #     Test project (broken, ignore it)
├── TNA/                                    # Submodule: custom FNA runtime
├── TrProtocol/                             # Submodule: net packet models for NetDebugger
├── CSharpEval/                             # Submodule: C# REPL engine for the in-game console
├── Open.NAT/                               # Submodule: dependency of vanilla game
├── TerraAngelSetup/                        # Toolchain project for setting up
├── steam/                                  # SteamCMD + vanilla game files, only used on linux
├── Microsoft.NET/                          # .NET Framework / XNA reference assemblies, only used on linux
└── fast.ps1                                # Project script: -Decompile -Patch -Compile -Diff -I18n
```

## TNA

TNA is a fork of FNA with vector and matrix types replaced with `System.Numerics`

## fast.ps1

| Flag | Effect |
| --- | --- |
| `-Decompile` | Decompiles the vanilla game into `src/Terraria`. |
| `-Patch` | Applies `./TerraAngelPatches` to `src/Terraria` and writes `src/TerraAngel`. |
| `-Compile` | Builds `src/TerraAngel/Terraria/Terraria.csproj` in Release with analyzers and warnings turned off. |
| `-Diff` | Regenerates `./TerraAngelPatches` from the current `src/TerraAngel`. Edit the patched source, then run this to produce the patch files. |
| `-I18n` | Rebuilds `src/TerraAngel/Terraria/Assets/i18n/template.pot`, merges it into every `.po` file, and compiles the `.mo` files. |

## Rules

- Never edit `./TerraAngelPatches` manually, always generate with `./fast.ps1 -Diff`
- Never launch the game client unless the user specified
- Make your vanilla game file edits **PATCH AWARE**. The term **PATCH AWARE** means
  - Keep your vanilla game file edits **MINIMAL**, e.g.
    - you wanna no-op `DrawIMEPanel`, instead of deleting it, you simply add a `return;` statement at the start.
    - you wanna no-op an if statement, instead of deleting it, you simply replace it with `if (false)`
    - you wanna make some statements conditional, you can wrap them with `if (condition) {}`, but with vanilla game statements unindented.
  - Never do code formatting on vanilla game files
  - Before stopping, check your modified patches with `git diff`, if any of the editted `.patch` file have patterns of `- (completely same vanilla code) + (completely same vanilla code)`, corrects them in `src/TerraAngel` and regenerate patches.
  - The above tricks make our patches more robust.
