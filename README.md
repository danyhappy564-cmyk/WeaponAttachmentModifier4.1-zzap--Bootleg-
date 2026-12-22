<p align="center">
  <a href="README.md"><img alt="한국어 (현재 문서)" src="https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-%ED%98%84%EC%9E%AC%20%EB%AC%B8%EC%84%9C-1f6feb?style=for-the-badge"></a>
  <a href="README.en.md"><img alt="English" src="https://img.shields.io/badge/English-Read%20in%20English-6e7681?style=for-the-badge"></a>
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

## 변경 이력

전체 변경 이력 2개는 [`changelog/`](changelog/) 폴더에 10개씩 나눠 있습니다 (번호가 클수록 최신, 최신 파일: [`CHANGELOG-001.md`](changelog/CHANGELOG-001.md)). 릴리즈별 요약은 [Releases](../../releases).

# Weapon Attachment Modifier

앞손잡이·개머리판·권총 손잡이·총구 장치의 **인체공학, 반동, 총열 내구도 소모**를 배수로 조절하는 모드입니다. 게임 안 F12로 바로 바꿀 수 있습니다.

**현재 기준 SPT 5.0**

SPT 4.1을 쓰시면 [이전 판(4.1)](https://github.com/danyhappy564-cmyk/WeaponAttachmentModifier4.1-zzap--Bootleg-/releases/tag/4.1)을 받으십시오. 소스는 [`4.1` 브랜치](https://github.com/danyhappy564-cmyk/WeaponAttachmentModifier4.1-zzap--Bootleg-/tree/refs/heads/4.1)에 있습니다.

원작: [McOnie/WeaponAttachmentModifier](https://github.com/McOnie/WeaponAttachmentModifier) (MIT). F12로 조절하는 클라 부분은 이 포크에서 넣은 것입니다.

## 쓰는 법

설치만 하면 아무것도 바뀌지 않습니다. 배수가 모두 `1.0`이기 때문입니다. 둘 중 **한 곳만** 골라 바꾸십시오. 두 곳을 다 바꾸면 서로 곱해집니다.

| 어디서 | 적용되는 때 |
|---|---|
| **F12** → Weapon Attachment Modifier | 바로. 진행 중인 레이드에 들고 간 총은 다음 레이드부터 |
| 서버의 `config/config.jsonc` | 서버를 다시 켤 때 |

## 설정 (F12)

| 묶음 | 조절하는 값 |
|---|---|
| `1. Foregrip` (앞손잡이) | 인체공학, 반동 |
| `2. Stock` (개머리판) | 인체공학, 반동 |
| `3. Pistol Grip` (권총 손잡이) | 인체공학 |
| `4. Muzzle Device` (소염기·제퇴기·소음기·어댑터) | 인체공학, 반동, 내구도 소모 |

값마다 `Multiplier`(배수)가 있습니다. 정확한 숫자를 넣고 싶으면 고급 설정의 `Override Mode`와 `Override Value`를 씁니다.

| Override Mode | 결과 |
|---|---|
| `Off` | 배수를 씀 |
| `HardSet` | 원래 값을 무시하고 넣은 값으로 |
| `Additive` | 원래 값 + 넣은 값 |

`0. General`의 `Enabled`를 끄면 원래 값으로 돌아갑니다.

### 배수의 뜻

| 값 | 계산 | 예 |
|---|---|---|
| 인체공학 | 1보다 크면 좋은 값은 커지고 나쁜 값은 줄어듦 | 2.0이면 `+10` → `+20`, `-10` → `-5` |
| 반동 | 그대로 곱함 | 1.5면 `-20%` → `-30%` |
| 내구도 소모 | 그대로 곱함 | 1.5면 `+50%` → `+75%` (총열이 빨리 닳음) |

## 부착물 하나만 바꾸기

`config.jsonc`의 `SpecificAttachmentOverrides`에 아이템 번호와 값을 적으면 그 부착물만 정확히 그 값이 됩니다. 파일 안에 예시가 있습니다. F12에는 이 기능이 없습니다.

## 설치

`WeaponAttachmentModifier-4.0.0.zip`을 SPT 폴더에 풉니다.

| 부분 | 위치 |
|---|---|
| 클라 | `BepInEx/plugins/WeaponAttachmentModifier/` |
| 서버 | `SPT_Runtime/user/mods/WeaponAttachmentModifier/` |

F12만 쓸 때는 클라만, 설정 파일만 쓸 때는 서버만 있어도 됩니다.

## 빌드

```
dotnet build WeaponAttachmentModifier.csproj -c Release
```

클라까지 함께 빌드되고 `release/WeaponAttachmentModifier-<버전>.zip`이 만들어집니다. 게임 설치 없이 빌드됩니다.

## 라이선스

MIT. [LICENSE](LICENSE) 참고.
