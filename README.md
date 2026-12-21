# Isaiahfeldt's FFXIV plugins

One custom Dalamud repository for these plugins:

| Plugin | Purpose | Command |
| --- | --- | --- |
| Dagobert | Marketboard pricing with duplicate-item caching and scheduled runs | `/dagobert` |
| Artisan (fork) | Crafting fork with one-click ingredient marketboard search | `/artisan` |
| Dualcast Gem | Movable Red Mage Dualcast/Swiftcast gem | `/dualcastgem` |
| Auto Grit | Configurable stance for all tanks on combat or PvE duty entry | `/autogrit` |
| Questionable (fork) | Quest automation with experimental BossMod Reborn support | `/qst` |

## Questionable fork — available for in-game testing

**15.756.3.65** is available through this feed. Source: [Isaiahfeldt/Questionable](https://github.com/Isaiahfeldt/Questionable), [exact release source](https://github.com/Isaiahfeldt/Questionable/tree/eb4a9b7fe). BossMod Reborn support was merged in [PR #1](https://github.com/Isaiahfeldt/Questionable/pull/1).

This adds Reborn detection, combat and solo quest-battle integration, and settings cleanup while preserving original Boss Mod support. Load only one BossMod variant. RSR remains a separate normal-combat option; solo quest battles use the loaded BossMod variant.

The Release build passes with zero warnings/errors, and all 12 isolated compatibility checks pass. Inline quest icons now use Dalamud shared textures instead of ImageSharp, removing that licensed build dependency. **In-game validation remains pending**, including icon appearance, solo-duty movement/actions, and cleanup on completion or cancellation.

Refresh `/xlplugins` and install Questionable from this repository. If Questionable is already installed from another repository, back up its configuration and reinstall from this feed if Dalamud retains the old source. Do not load upstream and fork copies simultaneously. No additional feed URL is required.

## Install

In Dalamud Settings, open Experimental / Custom Plugin Repositories and add:

```text
https://raw.githubusercontent.com/Isaiahfeldt/ffxiv/main/pluginmaster.json
```

Save, then open `/xlplugins` and install the plugins you want. You only need this one URL for all plugins hosted here.

When migrating from the old Dagobert-specific repository, back up your configuration, remove its old custom repository URL, and reinstall Dagobert from this repository if Dalamud still associates it with the old source. Do not load duplicate developer copies alongside installed plugins.

Both initial packages compile against Dalamud API 15. Their in-game automation still requires testing. Auto Grit applies the relevant stance for Gladiator/Paladin, Marauder/Warrior, Dark Knight, and Gunbreaker. Configure trigger toggles, jobs, delays, other-tank head start, retries, and chat messages with `/autogrit`. Disable it when you intend to off-tank without stance.

## Publish a plugin or update

Dualcast Gem source and testing instructions are available in [src/DualcastGem](src/DualcastGem/README.md). Version 0.2.0.0 is available in the plugin feed for in-game testing. Open `/dualcastgem` to configure or preview the gem.

Auto Grit source and behavior checks live in [src/AutoGrit](src/AutoGrit/README.md). Dagobert source lives in [Isaiahfeldt/Dagobert](https://github.com/Isaiahfeldt/Dagobert). This repository hosts their packages and shared installation manifest.

1. Build and test the plugin; increase its four-part assembly version for each update.
2. From this repository, import the resulting package:

   ```sh
   python3 scripts/update_repository.py /path/to/latest.zip
   ```

   You can supply several packages at once. This preserves other plugins and retains previous packages. The highest numeric version of each plugin is advertised; importing an older version will not downgrade it. Published package contents cannot be replaced without increasing the version.
3. Review `pluginmaster.json`, then commit and push the manifest and `plugins/` changes to `main`.
4. In Dalamud, refresh the plugin list and check for updates.

GitHub Releases and GitHub Pages are optional. All downloads come directly from versioned files in this repository. No separate plugin URL needs to be added in Dalamud for future plugins.

This updater maintains this central index. Individual plugin release workflows must publish here to automate updates; the existing Dagobert workflow currently still updates its older per-plugin repository.

## Scheduled Dagobert runs

Update Dagobert to 1.14.2.0 or newer. In `/dagobert` → **Scheduled Auto Pinch**, enable scheduling and set an interval in minutes (60 = one hour). Park within reach of a summoning bell with menus closed. **Run now** starts the first cycle when available; **Cancel and pause** stops automation until you resume it in this plugin session.

The plugin opens the bell, reprices enabled retainers, exits the bell, and waits the configured interval after finishing. It does not move or teleport. Busy/out-of-range characters wait; errors or interruptions during a run pause scheduling. Fresh prices are fetched each cycle, with duplicate-item cache reuse within that cycle. Bell interaction and repeated cycles still require in-game testing.

Dagobert 1.14.2.1 adds **Frequency** and **Random extra delay** sliders. A 60-minute frequency plus up to 10 extra minutes waits 60–70 minutes between cycles, measured after each completed run. Zero disables randomness; Run now bypasses the wait.

## Artisan ingredient marketboard shortcut

Artisan **5.0.3.2** is based on upstream 5.0.3. Ctrl+left-click an ingredient name in a crafting list (cards or table), or choose **Search in game marketboard** from its right-click menu. Artisan opens a reachable board or uses the open one, closes any item listing you are viewing, fills in the name, and runs the search. To fill only, untick **Submit marketboard search automatically** in that right-click menu. Shift-click copying is unchanged. In-game validation of automatic search is pending.

Source: [Isaiahfeldt/Artisan](https://github.com/Isaiahfeldt/Artisan). The package includes its original BSD license.

## Current installable updates

- **Artisan 5.0.3.2**: upstream 5.0.3, named-list commands (`/artisan retainer-main`), and Ctrl-click/context-menu marketboard search that closes open listings and submits automatically.
- **Dagobert 1.15.1.0**: upstream localized price-menu fix and optional closing of the retainer list; per-run identity-checked caching, scheduling, random delay, and retainer selection remain available.
- **Questionable 15.756.3.65**, **Auto Grit 0.2.0.0**, and **Dualcast Gem 0.2.0.0** remain current in this feed.

Refresh Dalamud's plugin installer and install updates. Release builds and custom checks passed; test the changed Artisan list UI and automation in-game.

### Umbra extensions

These install through **Umbra Settings → Plugins**, not the Dalamud feed. Repository owner: `Isaiahfeldt`.

| Repository | Current release |
| --- | --- |
| `Umbra.CounterSpyPlugin` | 1.4.0 — name filtering and ignore-party option |
| `Umbra.ExpandedPanels` | v0.1.5 (asset 0.1.5.1) — persistent grids, transparency, hidden unnamed categories, native Sit/Sleep support |

Both release ZIPs were checked for successful download and archive integrity. Use Umbra's plugin update controls and restart/reload if prompted. Do not load upstream Counter Spy alongside the fork.
