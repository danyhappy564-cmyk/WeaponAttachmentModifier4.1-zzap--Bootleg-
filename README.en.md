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

The full changelog (2 entries) is in the [`changelog/`](changelog/) folder, 10 per file (higher number = newer, latest: [`CHANGELOG-001.md`](changelog/CHANGELOG-001.md)). Per-release summaries: [Releases](../../releases).

# Weapon Attachment Modifier

Scales the **ergonomics, recoil and barrel durability burn** of foregrips, stocks, pistol grips and muzzle devices. Can be changed live in the F12 menu.

**Current target: SPT 5.0**

On SPT 4.1, use the [previous release (4.1)](https://github.com/danyhappy564-cmyk/WeaponAttachmentModifier4.1-zzap--Bootleg-/releases/tag/4.1). Its source is on the [`4.1` branch](https://github.com/danyhappy564-cmyk/WeaponAttachmentModifier4.1-zzap--Bootleg-/tree/refs/heads/4.1).

Original: [McOnie/WeaponAttachmentModifier](https://github.com/McOnie/WeaponAttachmentModifier) (MIT). The F12 client part was added in this fork.

## How to use

A fresh install changes nothing, because every multiplier is `1.0`. Pick **one** place to change values. If you use both, they multiply.

| Where | Takes effect |
|---|---|
| **F12** → Weapon Attachment Modifier | At once. A gun already carried into a raid changes from the next raid |
| `config/config.jsonc` of the server part | On server restart |

## Settings (F12)

| Section | Values |
|---|---|
| `1. Foregrip` | Ergonomics, recoil |
| `2. Stock` | Ergonomics, recoil |
| `3. Pistol Grip` | Ergonomics |
| `4. Muzzle Device` (flash hiders, compensators, suppressors, adapters) | Ergonomics, recoil, durability burn |

Every value has a `Multiplier`. For an exact number use `Override Mode` and `Override Value` in the advanced settings.

| Override Mode | Result |
|---|---|
| `Off` | Uses the multiplier |
| `HardSet` | Ignores the original value and uses yours |
| `Additive` | Original value + yours |

Turn off `Enabled` in `0. General` to return to the original values.

### What the multiplier does

| Value | Math | Example |
|---|---|---|
| Ergonomics | Above 1, bonuses grow and penalties shrink | At 2.0, `+10` → `+20` and `-10` → `-5` |
| Recoil | Plain multiply | At 1.5, `-20%` → `-30%` |
| Durability burn | Plain multiply | At 1.5, `+50%` → `+75%` (barrel wears faster) |

## Changing a single attachment

Add the item ID and values to `SpecificAttachmentOverrides` in `config.jsonc` and only that attachment gets exactly those values. The file contains an example. F12 does not offer this.

## Install

Extract `WeaponAttachmentModifier-4.0.0.zip` into the SPT folder.

| Part | Location |
|---|---|
| Client | `BepInEx/plugins/WeaponAttachmentModifier/` |
| Server | `SPT_Runtime/user/mods/WeaponAttachmentModifier/` |

The client alone is enough for F12, the server alone is enough for the config file.

## Build

```
dotnet build WeaponAttachmentModifier.csproj -c Release
```

Builds the client as well and creates `release/WeaponAttachmentModifier-<version>.zip`. No game install needed.

## License

MIT. See [LICENSE](LICENSE).
