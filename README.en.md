<p align="center">
  <a href="README.md"><img alt="한국어" src="https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-%ED%95%9C%EA%B5%AD%EC%96%B4%EB%A1%9C%20%EB%B3%B4%EA%B8%B0-6e7681?style=for-the-badge"></a>
  <a href="README.en.md"><img alt="English (this page)" src="https://img.shields.io/badge/English-This%20page-1f6feb?style=for-the-badge"></a>
</p>

### ⚠️ IMPORTANT NOTICE / DISCLAIMER

- **Original Author:** McOnie
- **Original Repository:** WeaponAttachmentModifier
- **Original Link:** https://github.com/McOnie/WeaponAttachmentModifier
- **License:** MIT
- **This Port By:** R_F (danyhappy564-cmyk) — unofficial, AI-assisted port. Not affiliated with or endorsed by the original author.

1. **Reflection & Take-Downs:** I deeply reflect on the ECOT incident. As an AI-assisted "vibe coder," I will immediately delete files if the original authors ask.
2. **No Re-Distribution:** These ported builds are unverified, temporary fixes. Please do NOT re-upload or share them anywhere else.
3. **Do Not Pester Original Authors:** Never report bugs or pester original modders regarding issues from my unofficial ports.
4. **Full Credit & Respect:** I will always credit original creators on GitHub and prioritize their decisions above all else.
5. **Support Original Creators:** Instead of using my ports, please visit the original authors' Forge pages to leave kind words or tips.

---

## Changelog

The full changelog (1 entry) is in the [`changelog/`](changelog/) folder, 10 per file (higher number = newer, latest: [`CHANGELOG-001.md`](changelog/CHANGELOG-001.md)). Per-release summaries: [Releases](../../releases).

# Weapon Attachment Modifier

Adjusts weapon attachment **ergonomics, recoil, and barrel durability burn**. Ported to **SPT 4.1.5**.

> Original: **McOnie** — https://github.com/McOnie/WeaponAttachmentModifier (SPT 4.0.3) · MIT
> This repository ports the original to 4.1 and adds a new BepInEx client plugin for **live adjustment through F12**.

## Two components

| | Location | Configure in | Applies |
|---|---|---|---|
| **Server mod** | `user\mods\WeaponAttachmentModifier` | `config\config.jsonc` | Written into the DB at server startup |
| **Client plugin** | `BepInEx\plugins\WeaponAttachmentModifier` | **F12** | Live, without restarting |

Both have **fully neutral defaults**: all multipliers are `1.0`, all overrides off. Installing alone changes nothing; adjust one component to see an effect.

**Their effects multiply.** The plugin uses the values received from the server as its baseline and applies its own settings on top. Use only one for tuning: leave `config.jsonc` unchanged and **adjust only through F12** (the convenient option), or leave F12 unchanged and edit the file. Setting both to 1.5 produces 2.25.

Neither requires the other. You can use the server mod or plugin alone.

## Using the BepInEx Configuration Manager (F12)

Launch the game, press **F12** → *Weapon Attachment Modifier*. Four sections:

- `1. Foregrip` — ergonomics, recoil
- `2. Stock` — ergonomics, recoil
- `3. Pistol Grip` — ergonomics
- `4. Muzzle Device` — ergonomics, recoil, durability burn (flash hiders, compensators, suppressors, and thread adapters share this section).

Each stat has a **Multiplier slider**. The **Advanced** toggle reveals *Override Mode* / *Override Value* for setting an exact number instead of a multiplier.

Changes apply when you release the slider. Returning to `1.0` or disabling `0. General → Enabled` **restores the exact server values**. Calculations always start from the original baseline, not the last modified value, so values cannot accumulate or get stuck.

One limitation: **guns already brought into an ongoing raid** retain their creation-time values. Adjust in the hideout or main menu to apply changes from the next raid.

## What the multipliers mean

### Ergonomics
Here, **the sign changes the meaning**: positive attachment ergonomics is a bonus, negative is a penalty. Multipliers therefore **increase bonuses** and **reduce penalties**:

- `+10` with `2.0` → `+20`
- `-10` with `2.0` → `-5`

Values above `1.0` always improve the gun; values below it always worsen it.

### Recoil
Simple multiplication. Attachment recoil values are percentages; more negative means greater recoil reduction:

- `-20%` with `1.5` → `-30%`
- `-20%` with `0.5` → `-10%`

### Durability Burn
Simple multiplication, muzzle devices only. Above `1.0`, the barrel wears faster:

- `+50%` with `1.5` → `+75%`

## Override modes

Both components use the same three modes in the same priority order: HardSet first, then Additive, then multipliers.

| Mode | Effect |
|---|---|
| **HardSet** | Ignores the item's value and uses your value |
| **Additive** | Item value **+** your value |
| **Off** / Multiplier | Applies the multiplier rules above |

Calculations live in the single file `Shared/AttachmentStats.cs`, **compiled into both** the server mod and plugin. Identical numbers in F12 and `config.jsonc` therefore produce identical results.

## Per-item overrides

Use template IDs in `config.jsonc`'s `SpecificAttachmentOverrides` to set individual attachment values. Listed items receive exactly those values and skip category tuning.

**Server only**: F12 has no list editor. Commented examples are included in the config. Only listed entries change; a stat absent from an item is ignored.

## Building

The default `SptRoot` in `Directory.Build.props` is `E:\SPT 4.1`. For other paths, create `local.props` (gitignored) or use the command line:

```
dotnet build -c Release -p:SptRoot="D:\내SPT경로"
```

Successful builds deploy automatically:

- `$(SptRoot)\SPT_Runtime\user\mods\WeaponAttachmentModifier\` — server mod, plus `config\config.jsonc` **only on the first build** (existing configs are never overwritten).
- `$(SptRoot)\BepInEx\plugins\WeaponAttachmentModifier\` — client plugin.

If running the server/game locks the DLL, use `-p:SkipDeploy=true`. To disable deployment entirely, set `SptRoot` to `CHANGE_ME`. Deployment runs only on Windows because `SptRoot` is a Windows path; force it elsewhere with `-p:OS=Windows_NT`.

## Changes for the 4.1 port

- `AbstractModMetadata` → `IModMetadata` interface (`IsBundleMod` removed, `HasPrepatcher` added); `IOnLoad.OnLoad()` → `OnLoadAsync(CancellationToken)`.
- `DatabaseServer` / `DatabaseTables` were removed, so `TemplateTable` is injected directly.
- `OnLoadOrder.PostDBModLoader` was removed. Moved to 4.1's final slot, `PostLoad`, so attachments added by other mods are also tuned.
- **Ergonomics and recoil are no longer rounded to integers.** The original accessed these through reflection and rounded on input. In 4.1 they are simply `double?`, and actual templates commonly contain values such as `-21.25` recoil and `-0.5` ergonomics. Multiplying `-0.5` ergonomics by `1.2` previously rounded to `-1`, causing a **67% error**. Nothing is rounded now.
- A missing or malformed `config.jsonc` now logs one error and changes nothing rather than terminating the server. This matters because **the original repository did not contain the config file the mod reads**.

## How the client plugin updates live

Writes tuned values directly to loaded client item templates. This works because none of the following paths cache them:

```csharp
// EFT.InventoryLogic.Mod
public float Ergonomics => GetTemplate<ModTemplate>().Ergonomics;

// EFT.InventoryLogic.Weapon
public float ErgonomicsDelta => Mods.Sum(mod => mod.Template.Ergonomics) / Mathf.Max(1f, Template.Ergonomics);
public float RecoilDelta    => Mods.Sum(mod => mod.Template.Recoil) / 100f;
```

Every read recalculates totals from the templates. A single slider therefore changes inspection, inventory stat bars, and actual gun recoil together without restarting.

**There are no Harmony patches.** `ItemFactory`, `ItemTemplates`, and the `ModTemplate` family are public in 4.1's deobfuscated assembly, requiring neither publicized builds nor `spt-reflection`, with nothing to rebind after game updates.

## Verification

- Client plugin: compiled against the **actual 4.1.5 `Assembly-CSharp.dll`** with zero warnings. Without reflection, compilation itself verifies binding.
- Server: 42 harness checks passed—priority (HardSet > Additive > multiplier), division for negative ergonomics and near-zero guards, decimal precision, individual overrides replacing category tuning, leaving unrelated items unchanged, case-sensitive config binding through SPT's own `JsonUtil`, and no crash for missing config.
- Deployment: both DLLs and config reached their intended locations in a replica `SPT_Runtime` + root `BepInEx` layout; edited configs were not overwritten.

## License

Original author: **McOnie**, MIT. See `LICENSE`.
