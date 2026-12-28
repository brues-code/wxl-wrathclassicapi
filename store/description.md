Addons written for Wrath Classic and retail call functions that the 3.3.5a client never had. WrathClassicAPI adds **550+ of those functions and 50+ events**, so those addons run with little or no change. Install it once and every addon can use it. No companion addon is needed.

## Highlights

- **Retail-like `/reload`.** New addon folders and new files load, and changes to `##` TOC lines apply. No restart.
- **Modern TOC files.** Addons that ship one folder for many game versions load as they do on newer clients.
- **Soft targeting.** Interact with the nearest NPC, corpse, chest or node with one key. Spells with no target go to the best enemy or friend in front of you.
- **Nameplates.** `C_NamePlate`, `NAME_PLATE_UNIT_ADDED` and `nameplateN` tokens for every unit function. Plates can stack, and friendly names can show in class colours.
- **Action bars.** `C_ActionBar`, with range and usable events for each slot, and key bindings that act when the key goes down.
- **Unit auras.** `C_UnitAuras` gives each aura as an `AuraData` table, and `UNIT_AURA_DELTA` lists what changed.
- **Cooldowns and status bars.** The modern cooldown sweep, edge and countdown numbers. Status bars that fill smoothly or from a duration.
- **Model scenes.** 3D creatures, players in their gear, mounts and spell visuals, with a camera you place.
- **Loss of control and text to speech.** `C_LossOfControl` reports each stun, fear and silence on you. `C_VoiceChat.SpeakText` reads text aloud.
- **Developer tools.** `/fstack` shows the frame under the mouse, and `/tinspect` opens any table.
- **Copy and paste** keeps every character: Cyrillic, Chinese, Korean, accents and symbols.

## Settings

Changes to how the game looks or plays, such as soft targeting, nameplate stacking and class-coloured names, are off until you turn them on. Every setting is on one page: **Interface Options → AddOns → WrathClassicAPI**.

## For addon authors

Call the modern API as you would on a newer client:

```lua
C_Timer.After(2, function() print("two seconds later") end)

local aura = C_UnitAuras.GetAuraDataByIndex("player", 1, "HELPFUL")
if aura then print(aura.name, aura.expirationTime - GetTime()) end
```

To check for the library, test `WRATH_CLASSIC_API_VERSION`.

## Documentation

Every function, event and cvar, one page per system, with examples: [docs/api](https://github.com/brues-code/wxl-wrathclassicapi/blob/main/docs/api/README.md). It is updated with every release.
