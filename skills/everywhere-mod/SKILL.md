---
name: everywhere-mod
description: >-
  Official developer guide, SDK reference, collectible hot-unload rules, extension recipes, and modding policy for building Everywhere mods (.NET 11 & Avalonia UI).
  Use when scaffolding, developing, packaging, testing, signing, publishing, or reviewing mods for Everywhere using Everywhere.Modding.Sdk, IMod/IModContext, everywhere.api (IChatUIRegistry, IChatRightSidebar, ChatWindow UI extensions), IStrategyRegistry/IStrategyProvider/IStrategyHook (blank-chat starters & activation hooks), ModAttachment/IModAttachmentRegistry, IChatToolRulesetRegistry, ModChatPlugin, OpenSettingsAsync/IModSettingsRegistry, ShadUI/Avalonia UI styling and navigation, cross-mod dependencies, repository indexes, or checking Everywhere's Modding Policy and Acceptable Use Guidelines.
license: Apache-2.0
metadata:
  author: Sylinko
  version: "1.0.0"
  repository: "https://github.com/Sylinko/Everywhere"
---

# Everywhere Mod Development Guide

**Everywhere** supports runtime-loaded, collectible `.NET 11` mods packaged with **`Everywhere.Modding.Sdk`**. Each mod loads into an isolated, collectible `AssemblyLoadContext` (`AssemblyOwner`), receives host services and lifecycle signals through `IMod` / `IModContext`, and supports hot enable, disable, update, rollback, and uninstall without restarting the application when resource reversal is clean (with `ModEngine` falling back cleanly to a restart prompt when complex integrations cannot immediately collect).

---

## Prerequisite: Enabling `Mod Creator` (`everywhere.creator`)

Everywhere ships a built-in developer mod **`Mod Creator`** (zh-Hans: **模组创作套件**, ID: `everywhere.creator`) that exposes the **`manage_mod_dev_host`** and **`manage_mod`** AI tools for host path discovery, isolated Watchdog-supervised `--dev-host` testing, hot-reload verification, and safe installation into the primary instance.

- **Opt-in by default (`EverywhereModDefaultEnabled=false`)**: Although `everywhere.creator` is bundled with Everywhere, it is **not installed or enabled by default**—it lives under **Mods → Discover** (模组 → 发现), **not** under **Mods → Installed** (已安装).
- **If `manage_mod_dev_host` or `manage_mod` is missing from your tool list**:
  1. **Do NOT improvise risky workarounds** (such as manually mutating `~/.everywhere` mod folders/state files or launching ad-hoc host processes to bypass `ModManager` / Dev Host).
  2. Instruct the user to open the Everywhere Main Window → **Mods** (`Puzzle` icon) → **Discover** tab → find **Mod Creator** (`everywhere.creator`) → click **Install** (and confirm it is enabled). If it is already installed yet the tools remain unavailable, ask the user to verify the plugin is enabled under **Custom Assistants → Tool Settings** for the active assistant and continue once loaded.
  3. Only fall back to manual `.zip` packaging (`dotnet build -c Release -t:EverywherePack`) + asking the user to import via **Mods → Import (`FileImport`) → Import `.zip` / Directory** when the user explicitly declines enabling `Mod Creator` or is developing outside Everywhere (e.g., in an external IDE or terminal).

---

## How to Load Reference Documents (Progressive Disclosure)

Keep context usage minimal by reading only the reference documents relevant to your current task.

1. **[Project SDK, Manifest & Repository Packaging](references/project-sdk-and-packaging.md)**
   - **Read first when setting up the environment, creating a mod project, configuring `.csproj` / `Everywhere.local.props`, or publishing packages/indexes.** Covers .NET 11 SDK terminal checks + `Creator` (`manage_mod_dev_host` & `manage_mod`), NuGet `<Project Sdk="Everywhere.Modding.Sdk/...">` vs. in-repo `<Import>`, bundled source generators (`I18N`, `Configuration`, `Mvvm`, `Avalonia`), `sylinko-nuget-feed` manual package alignment, MSBuild properties, `EverywhereStage`/`EverywherePack`, generated `mod.json`, and `Everywhere.Modding.Sdk` CLI (`check`, `keygen`, `build-index`).
2. **[Lifecycle, ModResource & Collectible Hot-Unload Rules](references/lifecycle-and-hot-unload.md)**
   - **Mandatory before writing `IMod`, event handlers, background tasks, caches, or UI code.** Covers `IMod`, `IModContext`, `ModResource`, `[RequiresMod]`, hot unload (`ModStopReason.Unload`) vs. exit (`ModStopReason.Exit`), `ModEngine`'s Avalonia `ContextIdle` sweep & GC retry loop, pragmatic hot-unload expectations (preferring hot unload where practical, without over-investing on host/Avalonia retention), leak-prevention checklist, and automated testing with `Everywhere.Modding.Testing.NUnit` (`[EverywhereModTest]` / `ModTestHost.RunAsync`).
3. **[Host Extension Points & End-to-End Recipes](references/extension-points-and-recipes.md)**
   - **Read when implementing real mod features.** End-to-end patterns grounded in Everywhere's reference mods: AI tools (`ModChatPlugin` & `IChatPluginManager`), persistent migrated settings (`context.OpenSettingsAsync` + `IModSettingsRegistry`), navigation pages & `.resx` localization (`MainViewModel.RegisterNavigationItem`, `LocaleManager`), extending `ChatWindow` via the official `everywhere.api` mod (`IChatUIRegistry` 4-level reversible slots including empty-state slots, `IChatRightSidebar`, `IChatWindowController`, `IChatSurfaceProjector`), durable custom chat attachments (`ModAttachment` & `IModAttachmentRegistry`), extensible tool rulesets (`IChatToolRulesetRegistry`), custom chat strategies and activation hooks (`IStrategyRegistry`, `IStrategyProvider`, `IStrategyHook`), consuming or designing extensible cross-mod APIs (`<EverywhereModDependency Include="..." />`, bundled `.xml` doc inspection, and `IDisposable` handles), and advanced non-public host integration (reflection, `[UnsafeAccessor]`, `IgnoresAccessChecksTo`, and reversible `MonoMod.RuntimeDetour` wrapped in `AssemblyLoadContext.EnterContextualReflection(null)`) when official APIs do not suffice.
4. **[UI Design & ShadUI Styling Guide](references/ui-and-shadui-styling.md)**
   - **Read before authoring or styling any Avalonia AXAML or C# UI.** Grounded in Everywhere's real ShadUI tokens and `Everywhere.Core` resources: surface/border/text/semantic colors, typography & radii, verified `Button`/`ToggleButton`/`Badge`/`TextBox`/`Card`/`Expander` style classes and `Assist` helpers, `TablerIcon` sizing, pure-C# dynamic resource binding, `ChatWindow` density safety rules, and common pitfalls (prefer theme tokens unless intentionally styling a custom look, avoid nonexistent `FluentTheme` keys, and do not instantiate `new ShadTheme()`).
5. **[Mod Ecosystem & Acceptable Use Policy](references/mod-policy-and-guidelines.md)**
   - **Mandatory before publishing, reviewing, or declaring mod metadata.** Defines multi-licensing (`AGPL-3.0-only` host + Mod Interface Additional Permission, `Apache-2.0` SDK/Skills), brand and artwork boundaries (`TRADEMARK.md`), reserved `everywhere` / `*sylinko*` identifiers, security and content compliance requirements, and platform integrity boundaries (prohibiting modification, concealment, or circumvention of Account, Cloud Sync, Official Model Gateway, Mod Verification, or official repository/website/sponsorship links).

---

## Quick Orientation Cheat Sheet

### Minimal External Mod `.csproj` (`Everywhere.Modding.Sdk`)

Always resolve and use the **latest** published `<sdk-version>` from NuGet.org dynamically rather than hardcoding a guessed version (`dotnet package search Everywhere.Modding.Sdk --source https://api.nuget.org/v3/index.json --prerelease --exact-match` or `https://api.nuget.org/v3-flatcontainer/everywhere.modding.sdk/index.json`), and align `<EverywhereHostVersion>` with the target host's `mod-host.json` (`[1.0.0-0,2.0.0-0)` includes `1.0.0-*` canary/prerelease builds as well as `1.x` stable releases):

```xml
<Project Sdk="Everywhere.Modding.Sdk/<sdk-version>">

  <PropertyGroup>
    <Version>1.0.0</Version>
    <EverywhereHostVersion>[1.0.0-0,2.0.0-0)</EverywhereHostVersion>
    <EverywhereModId>alice.hello</EverywhereModId>
    <EverywhereModCategory>general</EverywhereModCategory>
    <EverywhereModEntryType>Alice.Hello.HelloMod</EverywhereModEntryType>
    <EverywhereModAuthor>Alice</EverywhereModAuthor>
    <EverywhereModLicense>Apache-2.0</EverywhereModLicense>
  </PropertyGroup>

  <ItemGroup>
    <EverywhereModLocalization Include="en">
      <Name>Hello Everywhere</Name>
      <Description>Adds a sample greeting tool to Everywhere.</Description>
      <Readme>README.md</Readme>
    </EverywhereModLocalization>
  </ItemGroup>

</Project>
```

Pair with a gitignored `Everywhere.local.props` pointing to a mod-enabled Everywhere installation (containing `mod-host.json`), and build the distributable `.zip` with:

```bash
dotnet build -c Release -t:EverywherePack
```

### Extension Surfaces at a Glance

| Goal | Host API / Entry | Reversal Registration |
| :--- | :--- | :--- |
| **AI Chat Tools** | Subclass `ModChatPlugin`, register via `IChatPluginManager.RegisterChatPlugin(...)` | `context.Register(...)` or `DisposeAsync` (use UI thread on `Unload`, skip dispatcher on `Exit`) |
| **Web Search Providers** | Implement `IWebSearchEngineProvider` (or subclass `ApiKeyWebSearchEngineProvider` / `OptionalApiKeyWebSearchEngineProvider`) + register via `IWebSearchEngineRegistry.RegisterProvider(...)` | Dispose handle before flushing `OpenSettingsAsync(...)` (`Dispatcher.UIThread.InvokeAsync` on `Unload`, direct await on `Exit`) |
| **Persistent Settings** | `await context.OpenSettingsAsync(...)` (`SettingsEngine<T>`) | Dispose & flush inside `IMod.DisposeAsync()` (`finally` block) for both `Unload` and `Exit` |
| **Mod Settings UI** | `IModSettingsRegistry.Register(context, () => settings.SettingsItems)` | Dispose in `IMod.DisposeAsync()` before saving final settings |
| **Sidebar Navigation Page** | `MainViewModel.RegisterNavigationItem(IMainViewNavigationTopLevelItem)` on `Dispatcher.UIThread` | Pass returned `IAsyncDisposable` to `context.Register(...)` |
| **Localization (`.resx`)** | `LocaleManager.RegisterProvider(assembly, () => new ResourceManagerLocaleResourceProvider(...))` | Pass returned `IDisposable` to `context.Register(...)` |
| **ChatWindow UI & Sidebars** | Declare `<EverywhereModDependency Include="everywhere.api" />`, call `EverywhereApi.TryGetChat(...)` (`IChatUIRegistry`, `IChatRightSidebar`, `IChatWindowController`, `IChatSurfaceProjector`) inside `await Dispatcher.UIThread.InvokeAsync(...)` | Pass returned `IDisposable` handles (and event unsubscribe handles) to `context.Register(...)` |
| **Chat Strategies & Empty-State Starters** | Implement `IStrategyProvider` and/or `IStrategyHook`, register via `IStrategyRegistry.RegisterProvider(...)` / `RegisterHook(...)` | Pass returned `IDisposable` handle to `context.Register(...)` (dual-interface providers auto-unregister atomically) |
| **Durable Chat Attachments** | `ModAttachment` + `ModAttachmentHandler<TPayload>` via `IModAttachmentRegistry.Register(...)` & `ChatWindowViewModel.TryAddAttachment(...)` | `context.Register(...)` |
| **Chat Tool Rulesets** | `IChatToolRulesetRegistry.Register(context, ...)` (`IChatToolRulesetContributor` / `ChatToolRulesetOrder`) | `context.Register(...)` |
| **Cross-Mod Extensions** | Declare `<EverywhereModDependency Include="..." />` (automatic compile/test resolution + bundled `.xml` docs), check the target mod's `README.md` for its public API | Pass returned `IDisposable` / `IAsyncDisposable` tokens to `context.Register(...)` |

### Mandatory Engineering and Policy Requirements

1. **Practice clean teardown (with collectible hot unload as an advanced goal)**: Always dispose UI subscriptions, tasks, timers, detours, and host registrations in `DisposeAsync` or `context.Register(...)`, avoid reflection on global `JsonSerializerOptions.Default`, and never block on `Dispatcher.UIThread` when `context.StopReason == ModStopReason.Exit`. Prefer full collectible hot unload when straightforward, without over-investing if host or Avalonia internals hold a stubborn root.
2. **Maintain platform integrity**: Mods must not modify, conceal, intercept, replace, or circumvent Everywhere's Account/Auth, Cloud Sync, Official Model Gateway, Mod Verification/Signing, or built-in official repository, website, attribution, and sponsorship links.
3. **Respect reserved identifiers**: Exact `everywhere`, prefixes `everywhere.` / `everywhere-` / `everywhere_`, and any identifier containing `sylinko` (in any position, case-insensitive) are reserved exclusively for official Sylinko mods.
4. **Prefer native ShadUI styling by default**: Try to use `{DynamicResource ...}` tokens, verified `ShadUI` style classes, and `TablerIcon` (`Tabler.Avalonia`) unless your mod has a clear, intentional visual design of its own (in which case verify contrast in both light and dark modes). Always avoid nonexistent `FluentTheme` keys (`SystemControl*`) and never instantiate `new ShadTheme()` (`SystemAccentColors` is a process-wide singleton). See [UI Design & ShadUI Styling Guide](references/ui-and-shadui-styling.md).
