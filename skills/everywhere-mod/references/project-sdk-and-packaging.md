# Project SDK, Manifest & Repository Packaging

Everywhere mods are built with **`Everywhere.Modding.Sdk`**, packaged as ZIP archives containing `mod.json`, tested with **`Everywhere.Modding.Testing.NUnit`**, and optionally published to static HTTP/local repository indexes.

---

## 0. Development Environment & Creator Tools

1. **.NET 11 SDK**: Verify directly in your terminal with `dotnet --list-sdks` (`11.0.x` or preview matching the target Everywhere host). If missing, install the matching .NET 11 SDK (or `global.json`-compatible toolchain) via official `dotnet-install` / system package manager before running builds.
2. **Host Path Discovery & Dev Host Lifecycle (`everywhere.creator`)**:
   - **`everywhere.creator` (`Mod Creator` / 模组创作套件) is built in but opt-in (`EverywhereModDefaultEnabled=false`)**: It does **not** appear under **Mods → Installed** out of the box—users must install it from **Main Window → Mods (`Puzzle` icon) → Discover → Mod Creator (`everywhere.creator`) → Install** (and ensure its plugin is enabled under **Custom Assistants → Tool Settings** if restricted per assistant).
   - **When `manage_mod_dev_host` / `manage_mod` are missing in your tool list**: Do **not** invent ad-hoc workarounds (such as manually mutating `~/.everywhere` mod directories/state files or bypassing Dev Host on the live primary instance). Pause before testing/installing and guide the user to enable **Mod Creator** under **Mods → Discover** first; only fall back to `dotnet build -c Release -t:EverywherePack` + manual UI import if the user declines or works outside Everywhere.
   - Once enabled, call **`manage_mod_dev_host(action: "Status")`** first: it returns read-only host environment paths (`hostDirectory`, `hostDescriptorPath` / `mod-host.json`, `everywhereExecutablePath`, `userFolderPath`, `modSessionsDirectory`) alongside any running `--dev-host` sessions.
   - Use **`manage_mod_dev_host`** (`Launch` | `Stop` | `Status`) to manage Watchdog-supervised isolated `--dev-host` instances with readable shared logs (`devhost.log`, `process.log`), and **`manage_mod`** (`List` | `ImportOrReload` | `Enable` | `Disable` | `Uninstall`, targeting `DevHost` or `Main`) to hot-reload and verify collectible unload.
3. **Always Resolve Latest Package Versions & Self-Inspect On-Disk Artifacts**:
   - **Never guess or hardcode stale SDK/package versions**: Query NuGet.org dynamically for the latest `Everywhere.Modding.Sdk` (`dotnet package search Everywhere.Modding.Sdk --source https://api.nuget.org/v3/index.json --prerelease --exact-match` or `https://api.nuget.org/v3-flatcontainer/everywhere.modding.sdk/index.json`), and add library/test packages via `dotnet add package <PackageId> --prerelease` (omit `--prerelease` once targeting stable releases only).
   - **Treat installed artifacts as the ground truth**: Inspect `<EverywhereHost>/mod-host.json` (`Contents/MonoBundle/mod-host.json` on macOS) for the exact `hostVersion`, `modApiVersion`, and exported host assemblies; inspect `Sdk/Sdk.props`, `Sdk/Sdk.targets`, and `Sdk/ModTest.targets` inside the restored NuGet package cache (`~/.nuget/packages/everywhere.modding.sdk/<sdk-version>/`) for every supported `<EverywhereMod*>` property/item; and invoke `dotnet <sdk-tools-dir>/Everywhere.Modding.Sdk.dll` with no arguments to print the live CLI command synopsis.

---

## 1. Project Setup Modes

### 1.1 External Community Mods (NuGet MSBuild SDK — Recommended)

External mod projects reference the latest `<sdk-version>` of `Everywhere.Modding.Sdk` from NuGet.org as an MSBuild Project SDK:

```xml
<Project Sdk="Everywhere.Modding.Sdk/<sdk-version>">

  <PropertyGroup>
    <Version>1.0.0</Version>
    <EverywhereHostVersion>[1.0.0-0,2.0.0-0)</EverywhereHostVersion>
    <EverywhereModId>alice.translator</EverywhereModId>
    <EverywhereModCategory>productivity</EverywhereModCategory>
    <EverywhereModEntryType>Alice.Translator.TranslatorMod</EverywhereModEntryType>
    <EverywhereModAuthor>Alice</EverywhereModAuthor>
    <EverywhereModHomepage>https://github.com/alice/everywhere-translator</EverywhereModHomepage>
    <EverywhereModRepository>https://github.com/alice/everywhere-translator</EverywhereModRepository>
    <EverywhereModLicense>Apache-2.0</EverywhereModLicense>
    <EverywhereModLicenseFile>LICENSE</EverywhereModLicenseFile>
    <EverywhereModIcon>Assets/Icon.svg</EverywhereModIcon>
  </PropertyGroup>

  <ItemGroup>
    <EverywhereModLocalization Include="en">
      <Name>Translator</Name>
      <Description>Translates selected text with custom dictionaries.</Description>
      <Readme>README.md</Readme>
    </EverywhereModLocalization>
    <EverywhereModLocalization Include="zh-hans">
      <Name>翻译助手</Name>
      <Description>使用自定义词典翻译选中文本。</Description>
    </EverywhereModLocalization>
  </ItemGroup>

  <ItemGroup>
    <Content Include="LICENSE" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>

</Project>
```

> **Note on icons**: `<EverywhereModIcon>Assets/Icon.svg</EverywhereModIcon>` automatically packs the icon file into your mod package directory (`Assets/Icon.svg`) for `ModManager` and index tools. You do **not** need `<EmbeddedResource Include="Assets/Icon.svg" />`—runtime code such as `ModChatPlugin.BeautifulIcon` can read the file directly from `Path.Combine(context.InstallationDirectory, "Assets", "Icon.svg")` (or `.png`) to avoid duplicating the asset inside the DLL.

You can also use the explicit `<Sdk>` element if you need property evaluation before `Sdk.props`:

```xml
<Project>
  <Sdk Name="Everywhere.Modding.Sdk" Version="<sdk-version>" />
  ...
</Project>
```

#### Local Host Configuration (`Everywhere.local.props`)

`Sdk.props` sets `<TargetFramework>net11.0</TargetFramework>`, `<SelfContained>false</SelfContained>`, `<CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>`, and automatically imports `$(EverywhereLocalConfiguration)` (defaulting to `$(MSBuildProjectDirectory)/Everywhere.local.props`) if present.

Keep `Everywhere.local.props` gitignored and commit an `Everywhere.local.props.example`:

```xml
<Project>
  <PropertyGroup>
    <!-- Path to an installed Everywhere directory (or .app bundle on macOS) containing mod-host.json -->
    <EverywhereHost>C:\Program Files\Everywhere</EverywhereHost>
    <EverywhereHostVersion>[1.0.0-0,2.0.0-0)</EverywhereHostVersion>
  </PropertyGroup>
</Project>
```

- On macOS, if `EverywhereHost` ends with `.app`, `HostReferenceSet` resolves `<EverywhereHost>/Contents/MonoBundle/mod-host.json` automatically.
- In CI or scripted builds, pass `-p:EverywhereHost=/path/to/host` on the command line.

### 1.2 In-Repository Built-In / Workspace Mods

Mods developed inside the `Sylinko/Everywhere` repository import the workspace SDK directly instead of NuGet:

```xml
<Project>
  <Import Project="../../src/Everywhere.Modding.Sdk/Sdk/Sdk.props"/>
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <EverywhereModToolsDirectory>$(MSBuildThisFileDirectory)../../src/Everywhere.Modding.Sdk/bin/$(Configuration)/net11.0</EverywhereModToolsDirectory>
    <EverywhereHost Condition="'$(EverywhereHost)' == ''">$(MSBuildThisFileDirectory)../../src/Everywhere.Core/Everywhere.Core.csproj</EverywhereHost>
    ...
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="../../src/Everywhere.Modding.Sdk/Everywhere.Modding.Sdk.csproj"
                      ReferenceOutputAssembly="false" Private="false" ExcludeAssets="all"
                      GlobalPropertiesToRemove="$(_EverywhereHostPropertiesToRemove);TargetFramework"/>
  </ItemGroup>
  <Import Project="../../src/Everywhere.Modding.Sdk/Sdk/Sdk.targets"/>
</Project>
```

### 1.3 Bundled Build Tasks, Source Generators & Manual Host Package References

`Everywhere.Modding.Sdk` bundles both the host-aligned Avalonia XAML build tasks (`Avalonia.Build.Tasks.dll`, plus `AvaloniaVersion.props`, `AvaloniaItemSchema.xaml`, and `AvaloniaRules.Project.xml` so Visual Studio/Rider recognize Avalonia XAML capabilities automatically) and Roslyn analyzers/source generators out of the box—no workspace repository checkout is required:

- **`Avalonia.Generators` & `Avalonia.Analyzers.CSharp`**: XAML name/property generators and Avalonia compile-time diagnostics.
- **`CommunityToolkit.Mvvm.SourceGenerators`**: `[ObservableProperty]`, `[RelayCommand]`, `[ObservableRecipient]`, etc. (Roslyn 5.0 / .NET 11).
- **`Everywhere.Configuration.SourceGenerator`**: Generates `[GeneratedSettingsItems]` / `[GeneratedSettingsDescriptor]` boilerplate for `IModSettingsRegistry`.
- **`Everywhere.I18N.SourceGenerator`**: Generates strongly-typed `LocaleKey` accessors from `I18N/*.resx` (`AdditionalFiles` automatically wired by `BundledI18N.targets` when `EverywhereEnableI18N=true`; customize namespace via `<EverywhereI18NNamespace>`).

> **Deduplication & Custom `NuGet.Config` (`sylinko-nuget-feed`)**:
> - By default, mods and mod tests do **not** need manual `<PackageReference>` items for `Avalonia`, `CommunityToolkit.Mvvm`, `MessagePack`, `MonoMod.RuntimeDetour`, `Everywhere.Core`, or custom NuGet feeds—everything comes from `$(EverywhereHost)` and `Everywhere.Modding.Sdk` (`Everywhere.Modding.Testing` also bundles host-aligned `Avalonia.Headless` and `Avalonia.HarfBuzz` internally). In particular, do **not** manually bundle, copy, or ILRepack `MonoMod.RuntimeDetour` into a mod `.zip`: it must resolve from the host's non-collectible `Default` `AssemblyLoadContext`.
> - If a mod or mod test project **does** explicitly add `<PackageReference>` to Sylinko-customized host packages (such as Sylinko's custom `Avalonia` / `MessagePack` forks, `Porta.Pty`, `EverythingNetCore`, or `OfficeCLI`), configure **`https://nuget.sylinko.com/v3/index.json`** alongside `https://api.nuget.org/v3/index.json` with `<packageSourceMapping>` in `NuGet.Config` and inspect the target Everywhere host directory (`*.deps.json` / assembly versions) to keep package versions aligned with the host. `Sdk.targets` automatically disables duplicate bundled analyzers/tasks when explicit packages are present, and `ModPackager` still excludes host-owned assemblies from `.zip` outputs.

---

## 2. How Host References & `EverywhereHostVersion` Work

During build (`EverywhereImportHost`), the SDK runs `Everywhere.Modding.Sdk import` against `$(EverywhereHost)`:
1. Reads `mod-host.json` (`ModHostDescriptor`: `hostVersion`, `modApiVersion`, `framework`, `runtimeIdentifier`, `entryAssembly`).
2. Resolves all compile-time host assemblies (framework runtime, `Everywhere.Modding.Abstractions.dll`, `Everywhere.Core.dll`, Avalonia, ShadUI, `MonoMod.RuntimeDetour`, Microsoft.Extensions.AI, etc.) with `Private="false"` so they are **never copied into your mod package**.
3. During `EverywherePack`, `ModPackager` inspects your compiled DLL's assembly references:
   - If your mod uses **only** `Everywhere.Modding.Abstractions` and .NET runtime contracts, `EverywhereHostVersion` is optional (only `EverywhereModApiVersion` is checked).
   - If your mod references host implementation assemblies (such as `Everywhere.Core`, `Avalonia`, `ShadUI`, `MonoMod.RuntimeDetour`, etc.), **`EverywhereHostVersion` is required** (`MissingHostRange` error if omitted) and must match the build host (`BuildHostOutsideRange` if mismatched).
   - `EverywhereModApiVersion` defaults from `mod-host.json` as `[<major>.<minor>.<patch>,<major+1>.0.0-0)` (or exact `[<prerelease>]` for prerelease APIs).

---

## 3. MSBuild Properties & Items Reference

### Required Properties

| Property | Validation / Notes |
| :--- | :--- |
| `EverywhereModId` | Lowercase identifier matching `^[a-z0-9]+(?:[._-][a-z0-9]+)*$` (e.g. `alice.translator`). **Never use exact `everywhere`, prefixes `everywhere.` / `everywhere-` / `everywhere_`, or any identifier containing `sylinko`** — those are reserved for official mods. |
| `Version` | Valid SemVer string (e.g. `1.0.0`, `1.2.0-beta.1`). |
| `EverywhereModEntryType` | Full CLR type name of your public `IMod` class (e.g. `Alice.Translator.TranslatorMod`). |

### Optional Properties

| Property | Default / Purpose |
| :--- | :--- |
| `EverywhereModPlatform` | `universal` (omitted in `mod.json` as `UniversalModEntry`). Set e.g. `win-x64`, `win-arm64`, `osx-x64`, `osx-arm64`, `linux-x64`, `linux-arm64` for platform-specific mods (`PlatformModEntry`). |
| `EverywhereModCategory` | `general`. Recommended values: `appearance`, `productivity`, `search`, `automation`, `general`. Passed to `EverywherePack` outputs for index building. |
| `EverywhereHostVersion` | NuGet version range for host compatibility (e.g. `[1.0.0,2.0.0-0)`). Required when referencing host implementation assemblies. |
| `EverywhereModApiVersion` | NuGet version range for `Everywhere.Modding.Abstractions` contract compatibility. Auto-derived from host descriptor if omitted. |
| `EverywhereModPackagePath` | Output `.zip` path. Default: `$(OutputPath)$(EverywhereModId)-$(Version).zip`. |
| `EverywhereModAuthor` | Display author/publisher name (cannot be whitespace if specified). |
| `EverywhereModIcon` | Package-relative icon path (`.svg`, `.png`, `.jpg`, `.jpeg`, or `.webp`), e.g. `Assets/Icon.svg`. Emitted as an external icon asset up to `256 KiB` in `format: 2` indexes (legacy `format: 1` inline limit is `32 KiB`). |
| `EverywhereModHomepage` | Absolute `http://` or `https://` URL without embedded credentials. |
| `EverywhereModRepository` | Absolute `http://` or `https://` URL of the mod's source repository. |
| `EverywhereModRepositoryDirectory` | Relative path inside the monorepo if applicable (e.g. `mods/my-mod`). |
| `EverywhereModLicense` | SPDX license expression (e.g. `Apache-2.0`, `MIT`, `AGPL-3.0-only`) or `LicenseRef-...`. Required if `EverywhereModLicenseFile` or acceptance is set. |
| `EverywhereModLicenseFile` | Package-relative path to license text bundled in the package (e.g. `LICENSE`). Must be included via `<Content>` / `<None Pack="true">`. |
| `EverywhereModRequireLicenseAcceptance` | `true` / `false`. Prompts user confirmation in the UI before installation when `true`. |
| `EverywhereModIncludeXmlDocumentation` | `false` by default. Set to `true` on library/API mods (such as `everywhere.api` and `everywhere.themes`) to package `<AssemblyName>.xml` alongside exported managed DLLs in `.zip` outputs for downstream IDE and AI agent IntelliSense. |

### MSBuild Items

1. **Localizations (`<EverywhereModLocalization>`)**:
   ```xml
   <EverywhereModLocalization Include="en">
     <Name>My Mod</Name>
     <Description>Short catalog summary.</Description>
     <Readme>README.md</Readme>
   </EverywhereModLocalization>
   ```
   - `Include` must be a valid BCP-47 language tag (`^[A-Za-z]{1,8}(?:-[A-Za-z0-9]{1,8})*$`).
   - Root `README.md` (`en` fallback) and `README.<lang>.md` files are automatically discovered and packed unless explicitly excluded with `<Content Remove="..." />` or `Pack="false"`.

2. **Mod Dependencies (`<EverywhereModDependency>`)**:
   ```xml
   <ItemGroup>
     <!-- 1. Host built-in mod (resolved from $(EverywhereHost) embedded Everywhere.BuiltInMods via PEReader, or source Build.BuiltInMods.props) -->
     <EverywhereModDependency Include="everywhere.api" />

     <!-- 2. Explicit sibling source project -->
     <EverywhereModDependency Include="alice.lib"
                              Project="../Alice.Lib/Alice.Lib.csproj" />

     <!-- 3. Explicit .zip package or unpacked stage directory (configurable per machine via Everywhere.local.props or -p:) -->
     <EverywhereModDependency Include="vendor.provider-mod"
                              Version="[1.0.0,2.0.0-0)"
                              Package="$(VendorProviderPackage)" />
   </ItemGroup>
   ```
   - Supports **three deterministic resolution modes** during `EverywhereResolveModDependencies` (`resolve-deps`): explicit `Project`, explicit `Package` (`.zip` or unpacked directory), or `$(EverywhereHost)` built-in mods.
   - Automatically injects `<Reference Private="false" />` items plus extracted `.xml` doc files under `obj/.../everywhere-mod-deps/`—no separate NuGet package or manual DLL `<Reference>` is required.
   - When `Version` or `Assemblies` are omitted, the SDK infers `[<resolved>,<nextMajor>.0.0-0)` and exported assembly simple names from the resolved package; when `Version` is specified, the build validates the resolved dependency against that SemVer range (`IncompatibleModDependency`).
   - `ModPackager` automatically **excludes** declared dependency assemblies and their sidecar `.deps.json` / `.pdb` / satellite assemblies from your `.zip`, while `ModTest.targets` propagates dependency stage paths to `ModTestHost` in dependency-first order during `dotnet test`.
   - Use standard MSBuild `Include="<mod-id>"` (`%(Identity)`). For optional dependencies (`Optional="true"`), still guard runtime access with `context.Mods.IsAvailable(...)` and isolate references behind a separate helper or `[MethodImpl(MethodImplOptions.NoInlining)]`.

3. **Extra Package Files & Native Binaries**:
   - `<Content>` items (with `Pack` != `false`) and `<None Pack="true">` are packed relative to `PackagePath` (or project-relative path).
   - Native libraries from `<RuntimeIdentifier>` NuGet packages (`NativeCopyLocalItems`) are automatically placed under `runtimes/<rid>/native/`.

---

## 4. Packaging & Repository Index Tooling

### Creating the Mod `.zip`

```bash
dotnet build -c Release -t:EverywherePack
```

The SDK first runs **`EverywhereStage`** (`mod-stage`) to materialize unpacked files into `obj/.../everywhere-stage`, excludes host-owned and dependency-mod assemblies, validates all paths/URLs/licenses, computes integrity metadata, generates `mod.json` (`schemaVersion: 1`), and then archives `$(EverywhereModPackagePath)` while emitting `PackageCreated` JSON to stdout.

### Validating & Publishing an Index via `Everywhere.Modding.Sdk` CLI

The packaged SDK ships a command-line tool (`tools/<tfm>/Everywhere.Modding.Sdk.dll`; run without arguments to view the exact synopsis, including `resolve-deps` for dependency staging and `merge` for multi-platform archives):

```bash
# 1. Validate an unpacked mod directory's mod.json
dotnet <sdk-tools-dir>/Everywhere.Modding.Sdk.dll check ./unpacked-mod

# 2. Generate an ECDSA P-256 signing key pair (PEM private key + SPKI base64 public key)
dotnet <sdk-tools-dir>/Everywhere.Modding.Sdk.dll keygen ./mod-signing.key.pem ./mod-signing.pub

# 3. Build (and optionally sign) a repository index.json from one or more mod .zip packages
dotnet <sdk-tools-dir>/Everywhere.Modding.Sdk.dll build-index ./repo-spec.json ./repo/index.json ./mod-signing.key.pem
```

#### `repo-spec.json` Schema (`ModIndexBuildSpec`)

```json
{
  "format": 2,
  "id": "alice.mods",
  "title": {
    "en": "Alice's Mod Repository",
    "zh-hans": "Alice 的模组仓库"
  },
  "description": {
    "en": "Community extensions for Everywhere."
  },
  "mirrors": [],
  "layout": "directory",
  "inlineVersionLimit": 1,
  "packages": [
    {
      "path": "./artifacts/alice.translator-1.0.0.zip",
      "publishedAt": 1795300000,
      "category": "productivity",
      "labels": ["verified"],
      "keywords": ["translate", "dictionary"],
      "isDefaultEnabled": false,
      "channels": ["stable"]
    }
  ]
}
```

- `layout`: `"directory"` copies archives, icons (`icons/<modId><ext>`), and cold version shards (`versions/<modId>.json`) into the output directory; `"release"` targets external release artifact URLs (`releaseTag` / `artifactUrl`), extracts flattened icons (`../<latestTag>/icon<ext>`), READMEs, licenses, and third-party notices under `release-assets/<tag>/` (`../<tag>/<asset>`), emits hash-anchored cold shards under `release-assets/<modId>/versions.<sha8>.json` (`../<modId>/versions.<sha8>.json`), and rejects duplicate release tags globally.
- `inlineVersionLimit`: Defaults to `1` for `format: 2` (retaining channel-assigned versions plus the newest `1` version inline in `index.json`, and sharding older versions into `versionsUrl` anchored by `versionsSha256` and `totalVersionCount`).
- When signed with `private-key-pem`, `ModIndexBuilder` writes an ECDSA P-256 signature (`everywhere-mod-index-v2\n` canonical `JsonNode` payload; legacy `format: 1` generation is no longer supported in current SDK builds) verified by Everywhere's `ModArtifactVerifier` when users subscribe in **Mods → Sources** (with TOFU key pinning on first add).
- **Distribution channels, deep links & README badges**:
  - Publish independently via a self-hosted HTTPS `format: 2` index, submit a `mods/<mod-id>/mod.json` PR (with optional SLSA Build Provenance and Scoop-style trusted autoupdate) to [`Sylinko/everywhere-mod-registry`](https://github.com/Sylinko/everywhere-mod-registry), or submit source code under `community-mods/<mod-id>/` in [`Sylinko/everywhere-mods`](https://github.com/Sylinko/everywhere-mods).
  - Everywhere handles `sylinko-everywhere://mods/{add-source,install/<mod-id>,open/<mod-id>}` deep links (always prompting explicit user confirmation). For GitHub READMEs, use the official HTTPS launch pages and adaptive light/dark `<picture>` SVG badges (`/badges/mod.svg` & `/badges/source.svg`) generated at **[everywhere.sylinko.com/mods/badges](https://everywhere.sylinko.com/mods/badges)**.
  - **GitHub discovery topics**: Add **`everywhere-mod`** on individual mod repositories and **`everywhere-mod-registry`** on self-hosted index repositories. See [`docs/Modding/RepositoryIndexV2.md`](https://github.com/Sylinko/Everywhere/blob/main/docs/Modding/RepositoryIndexV2.md) for the full `format: 2` schema, `revocations.json`, `provenance`, and `abuseReportUrl` specification.
