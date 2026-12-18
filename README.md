<div align="center">

<img src="patches-bundle.png" alt="Bettercord" width="96" height="96" />

# Bettercord

**188 offline-first patches, QoL tools, Quest Studio, Rich Presence Studio, Custom Branding, and privacy guards for Discord on Android.**  
Built for **[Morphe](https://morphe.software)** (Morphe Manager & Morphe CLI) and signed with **`MorpheSig1` (Ed25519)**.

> [!CAUTION]
> **Personal Hobby Project — Expect Rough Edges**  
> Bettercord is built for fun. **Bugs and breakage across Discord updates happen — use at your own caution.**  
> For a more polished daily driver, consider an active community-maintained Android Discord client mod with a full plugin ecosystem.

[![Release](https://img.shields.io/github/v/release/Kevz-ozz/Bettercord-Patches?style=flat-square&color=6366f1&label=Stable)](https://github.com/Kevz-ozz/Bettercord-Patches/releases/tag/v0.0.13)
[![Beta](https://img.shields.io/badge/Pre--release-v0.0.14--beta.2-f59e0b?style=flat-square)](https://github.com/Kevz-ozz/Bettercord-Patches/releases/tag/v0.0.14-beta.2)
[![Discord Target](https://img.shields.io/badge/Discord-357.17%20Stable-5865F2?style=flat-square&logo=discord&logoColor=white)](https://github.com/Kevz-ozz/Bettercord-Patches/releases/latest)
[![Patches](https://img.shields.io/badge/Morphe%20Patches-188-10b981?style=flat-square)](PATCHES.md)
[![Signed](https://img.shields.io/badge/MorpheSig1-Ed25519%20Signed-0ea5e9?style=flat-square)](morphe-signing.pub)
[![Build](https://img.shields.io/github/actions/workflow/status/Kevz-ozz/Bettercord-Patches/build.yml?branch=main&style=flat-square&label=CI)](https://github.com/Kevz-ozz/Bettercord-Patches/actions)
[![License](https://img.shields.io/github/license/Kevz-ozz/Bettercord-Patches?style=flat-square&color=475569)](LICENSE)

<br/>

<a href="https://morphe.software/add-source?github=Kevz-ozz/Bettercord-Patches&name=Bettercord">
  <img src=".github/assets/add-to-morphe.svg" alt="Add to Morphe" height="44" />
</a>

<br/>

[**All 188 Patches**](PATCHES.md) &nbsp;·&nbsp; [**Patching Guide**](docs/morphe-patching-guide.md) &nbsp;·&nbsp; [**Changelog**](CHANGELOG.md) &nbsp;·&nbsp; [**Contributing**](CONTRIBUTING.md) &nbsp;·&nbsp; [**Issues**](https://github.com/Kevz-ozz/Bettercord-Patches/issues)

</div>

## 3-Step Install

1. **Get Morphe Manager** from [MorpheApp/morphe-manager](https://github.com/MorpheApp/morphe-manager/releases) and add Bettercord via the **Add to Morphe** button above (or **Sources → + → Remote** with `https://github.com/Kevz-ozz/Bettercord-Patches`).
2. **Pick Discord `357.17 - Stable` (`357017`)** (`.apkm` from APKMirror). Optionally enable **Custom branding** to install side-by-side as `com.discord.bettercord` (**Disable Play Store updates** stays on by default for non-mount installs).
3. **Patch, install, and configure** inside **Discord Settings → Bettercord → Bettercord Hub**. Every feature starts **off** by default.

> **Bundle Signature (`MorpheSig1`):** Official releases are Ed25519-signed ([`morphe-signing.pub`](morphe-signing.pub), fingerprint `012b d0c1 2686 9d44`).  
> **Keystore Note:** Patched APKs are signed with your own Morphe keystore. Installing over `com.discord` requires uninstalling stock Discord first unless **Custom branding** is enabled.

## Stable vs. Pre-release

| Channel | Branch | Version | Status & How to Get It |
| :--- | :--- | :--- | :--- |
| **Stable** | `main` | [`v0.0.13`](https://github.com/Kevz-ozz/Bettercord-Patches/releases/tag/v0.0.13) | Recommended default. Selected automatically in Morphe Manager. |
| **Pre-release** | `dev` | [`v0.0.14-beta.2`](https://github.com/Kevz-ozz/Bettercord-Patches/releases/tag/v0.0.14-beta.2) | Early fixes & UI polish (expect rough edges). Enable **Pre-release patches** in Morphe Manager — it reads `refs/heads/dev/patches-bundle.json`. |

## Current Status (`357.17 - Stable`)

- **Discord target:** `357.17 - Stable` (`357017`) with `188` Morphe patches (`5` privacy blockers on by default, all feature toggles off by default).
- **In progress:** Next beta builds are actively tested in a private lab before promotion to `dev`. Read-only diagnostics are also being added to map Discord's upcoming native/Rust **Phoenix** UI (current JS patches do not run inside Phoenix yet).
- **Verification:** `signature_audit.py`, `runtime_audit.cjs --built`, and `verify_apk.py` run automatically against stock `357.17` HBC98 and DEX linkage; live voice calls, real DM sends, screenshare capture, and Quest/Badge heartbeats remain manual-only.

## Risk Levels & Transparency

Every feature starts **disabled** until you turn it on inside Discord. Patches are labeled in three tiers across Morphe descriptions and in-app settings cards:

| Tier | What It Means | Patches |
| :--- | :--- | :--- |
| **Safe** | Local UI, QoL, appearance, voice comfort, or privacy guards that do not spoof Discord state or automate API calls. | All remaining 175 patches (composer counter, persistent drafts, Theme Gallery, Custom Wallpapers, Custom Add-ons, quiet hours, chat export, local nicknames, user timezones, reminders, timestamp builder, etc.) |
| **Client-Only** | Unlocks client UI controls locally or uses a local fallback; Discord's servers may still enforce Nitro/entitlement limits. | `Unlock 1080p/60fps streaming`, `Unlock soundboard sounds`, `Unlock Spotify free features`, `Unlock Nitro themes`, `Unlock app icons`, `Send Nitro stickers and emojis as links`, `Force Krisp fullband noise cancellation` |
| **Account Risk** | Spoofs client/gateway state, automates heartbeats, creates rapid extra API calls, or permanently deletes channels without confirmation. Requires an in-app confirmation before turning on. | `Complete badges automatically`, `Complete Quests automatically`, `Platform spoof`, `Delete without a trace`, `Edit without "(edited)"`, `Fast delete channels` |

> **Translations:** Bettercord ships 29 non-English language packs alongside English. Non-English strings are machine-translated; fixes via PR or issues are welcome.

## Highlights

| Area | What's Included |
| :--- | :--- |
| **Bettercord Hub & Presets** | Collapsible **Features & Patches** browser with category filters & typo-tolerant search, plus **Presets & Quick Setup** (9 built-in profiles, preview, undo & custom presets). |
| **Achievements & Social** | **Discord Achievements v2** (43 Bronze–Platinum trophies across 6 categories, streaks, share cards & offline `bc1:` **Friend Compare**). |
| **Rich Presence Studio** | Custom Playing / Streaming / Listening / Watching / Competing statuses with external image URLs, 2 buttons, party size, timers & saved profiles. |
| **Custom Branding & AMOLED** | **APK-level:** Custom app name, side-by-side package (`com.discord.bettercord`), 16 icon colors, custom icons & notification color. **In-app:** Pitch-black AMOLED, Custom Themes, Material You, Icon Packs & live branding. |
| **Daily QoL & Voice** | Word filter, unread/mentions inbox, quick replies, invite preview, keep deleted messages, persistent drafts, quiet hours, voice volume boost (up to 500%), keep screen awake, Translate (`/tr`) & Android 14–17 screenshare fixes. |
| **Safety & Diagnostics** | Offline-first (only ReviewDB, Translate, Fix link previews & Tenor GIFs use external APIs when enabled). Includes Crash-Loop Safe Mode, per-hook & Flux circuit breakers, JSON backups & Troubleshooting report. |

## Privacy Patches *(On by Default)*

| Patch | What It Stops |
| :--- | :--- |
| **Disable analytics** | Discord usage and event tracking |
| **Disable crash reporting** | Sentry crash uploads and breadcrumbs |
| **Disable telemetry and touch logging** | Frame jank telemetry, TTI markers, and tap logging |
| **Disable advertising identifiers** | Reading your Android Google Advertising ID |
| **Disable install attribution** | AppsFlyer install and session tracking |

## Building From Source

Requires **Python 3.10+**, **Java 21**, and **Node.js 24** (see `.nvmrc`).

```bash
python3 scripts/sign_bundle.py --self-test    # verifies MorpheSig1 against Morphe's Ed25519 vector
python3 scripts/build.py                      # builds & signs patches/build/libs/patches-0.0.13.mpp + PATCHES.md
python3 scripts/build.py --check-metadata     # validates patches-bundle.json, public_key & Morphe DEX linkage
python3 scripts/release_notes.py --check      # validates CHANGELOG.md format for Morphe Manager
python3 scripts/hbc/signature_audit.py        # audits runtime module/export contracts against Discord 357.17 HBC98
node scripts/hbc/runtime_audit.cjs --built    # AST scope, dead-code, Rules-of-Hooks & full UI render audit
python3 scripts/verify_apk.py <discord.apkm>  # patches & verifies signed APK via Morphe CLI + VerifyApkKt
```

## Credits

- **Discord Achievements** (`achievements`) is inspired by **`ilickft`**'s Revenge Achievements plugin.
- Bug reports, translations, testing & feature ideas (`#1`–`#60`): `@2kshoka`, `@6ixOnTop`, `@BIRDY141`, `@CheerioTheCat89`, `@CreeperboytriGM`, `@DeHaos`, `@Del235`, `@Everettwuzhere`, `@FexFIZZ`, `@HUE-Stern`, `@JokkoMoritz`, `@MalignantApoptosis`, `@NMBlanco`, `@NaenWhite`, `@Nebroc351`, `@Obegg`, `@PittePat`, `@RABIDYOTE`, `@Spirito90`, `@ViictorNunes`, `@XXXTofig`, `@Zolnyx`, `@dkhanh79`, `@dxckie-cell`, `@edentenza`, `@farizmohd70`, `@gaiseric56`, `@ha5680162-source`, `@ilickft`, `@ipratikbhoir`, `@kamadotanjirodemonlayerhashira-web`, `@keydolt`, `@kha0sk1ng`, `@masterwukong`, `@pohir88-lang`, `@r7c7d7`, `@semi-column`, `@undashdawn`, `@witherstormplaz`, `@Wolfkid200444`.
- Third-party attributions are in **[NOTICE](NOTICE)**.

## Support & License

Bettercord is free and open-source under **[GPL-3.0](LICENSE)**. If you find it useful and want to help cover dev/testing time, optional support is available on [GitHub Sponsors](https://github.com/sponsors/Kevz-ozz) or [Ko-fi](https://ko-fi.com/kpatch) — never required.
