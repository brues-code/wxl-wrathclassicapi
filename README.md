# WrathClassicAPI for WarcraftXL

[![Latest release](https://img.shields.io/github/v/release/brues-code/wxl-wrathclassicapi?label=release)](https://github.com/brues-code/wxl-wrathclassicapi/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/brues-code/wxl-wrathclassicapi/total)](https://github.com/brues-code/wxl-wrathclassicapi/releases)
![Client](https://img.shields.io/badge/client-3.3.5a%20%2812340%29-8a5cc8)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later-blue)](https://github.com/brues-code/WrathClassicAPI)

**The modern WoW API on the 3.3.5a client.** WrathClassicAPI adds 550+
functions and 50+ events from later versions of the game, so addons written
for Wrath Classic and retail run with little or no change. It is a
[WarcraftXL](https://warcraftxl.github.io/) extension: install it once, and
every addon can use it. No companion addon is needed.

## Install

- **From the WarcraftXL hub:** open the store, find **WrathClassicAPI** and
  click **Install**.
- **By hand:** download `wxl-wrathclassicapi.dll` from the
  [latest release](https://github.com/brues-code/wxl-wrathclassicapi/releases/latest)
  and put it in `<client>\Extensions\wxl-wrathclassicapi\`.

## Highlights

| Feature | What you get |
|---------|--------------|
| [Retail-like `/reload`](docs/api/AddOns.md#reload-picks-up-new-addons-and-new-files) | `/reload` loads new addon folders and new files, and applies changes to `##` TOC lines. No restart. |
| [Modern TOC files](docs/api/AddOns.md#modern-toc-files) | Addons that ship one folder for many game versions load as they do on newer clients. |
| [Soft targeting](docs/api/SoftTargeting.md) | Interact with the nearest NPC, corpse, chest or node with one key. Spells with no target go to the best enemy or friend in front of you. |
| [Nameplates](docs/api/Nameplates.md) | `C_NamePlate`, `NAME_PLATE_UNIT_ADDED` / `_REMOVED` and `nameplateN` tokens for every unit function. Plates can stack, and friendly names can show in class colours. |
| [Action bars](docs/api/ActionBar.md) | `C_ActionBar`, with range and usable events for each slot, and key bindings that act when the key goes down. |
| [Unit auras](docs/api/UnitAuras.md) | `C_UnitAuras` gives each aura as an `AuraData` table, and `UNIT_AURA_DELTA` lists what was added, changed and removed. |
| [Cooldowns](docs/api/Cooldown.md) and [status bars](docs/api/StatusBar.md) | The modern cooldown sweep, edge and countdown numbers. Status bars that fill smoothly or from a duration. |
| [Model scenes](docs/api/ModelScene.md) | `CreateFrame("ModelScene")`: 3D creatures, players in their gear, mounts and spell visuals, with a camera you place. |
| [Loss of control](docs/api/LossOfControl.md) | `C_LossOfControl` reports each stun, fear, silence, root and lockout on you. |
| [Text to speech](docs/api/VoiceChat.md) | `C_VoiceChat.SpeakText` reads text aloud with the voices on your computer. |
| [Developer tools](docs/api/Tooltip.md#fstack-showhidden-showregions-showanchors) | `/fstack` and `/tinspect` show the frame under the mouse and let you inspect any table. |
| [Copy and paste](docs/api/Client.md#copy-and-paste-keep-every-character) | Edit boxes keep every character: Cyrillic, Chinese, Korean, accents and symbols. |

Every setting the library adds is on one page: **Interface Options →
AddOns → WrathClassicAPI**.

## For addon authors

Call the modern API as you would on a newer client:

```lua
C_Timer.After(2, function() print("two seconds later") end)

local aura = C_UnitAuras.GetAuraDataByIndex("player", 1, "HELPFUL")
if aura then print(aura.name, aura.expirationTime - GetTime()) end

local f = CreateFrame("Frame")
f:RegisterEvent("NAME_PLATE_UNIT_ADDED")
f:SetScript("OnEvent", function(_, _, unit) print(UnitName(unit), "has a nameplate") end)
```

To check for the library, test `WRATH_CLASSIC_API_VERSION` (for example
`11403` for v1.14.3).

The full reference is in **[docs/api](docs/api/README.md)**: every
function, event and cvar, one page per system, with examples. It is
updated with every release, so it matches the build you download.

## How it relates to WrathClassicAPI

The API itself lives in the
[WrathClassicAPI](https://github.com/brues-code/WrathClassicAPI) core. That
repository also builds a standalone DLL for LichLoader. This repository
builds the same core as a WarcraftXL extension. Its hooks go through
WarcraftXL's hook registry, so it works next to other extensions that hook
the same game functions.

## Building from source

You need Visual Studio with the C++ desktop workload and CMake 3.20 or
later. The build is **Win32 only**, because the client is 32-bit.

Clone this repository next to the core and the
[WarcraftXL SDK](https://github.com/WarcraftXL/wxl-core):

```
C:\Git\
├── wxl-core            (WarcraftXL SDK headers)
├── WrathClassicAPI     (the core)
└── wxl-wrathclassicapi (this repository)
```

```powershell
git clone https://github.com/WarcraftXL/wxl-core
git clone --recursive https://github.com/brues-code/WrathClassicAPI
git clone https://github.com/brues-code/wxl-wrathclassicapi
cd wxl-wrathclassicapi

cmake -B build -A Win32
cmake --build build --config Release
```

- Clone the core with `--recursive`, because it builds its submodules. If
  you cloned it without that, run `git submodule update --init --recursive`
  in that folder.
- If the other two folders are somewhere else, add
  `-DWXL_CORE_DIR=<path>` and `-DWRATHCLASSICAPI_DIR=<path>` to the first
  `cmake` command.
- The DLL is `build/Release/wxl-wrathclassicapi.dll`. To copy it into a
  client after every build, add `-DCLIENT_PATH="C:\WoW\WoW 3.3.5"` to the
  first `cmake` command.

## License

GPL-3.0-or-later, the same as the
[WrathClassicAPI](https://github.com/brues-code/WrathClassicAPI) core.
