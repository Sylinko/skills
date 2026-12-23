# Host Extension Points & End-to-End Recipes

Everywhere mods interact with the host through standard .NET DI services (`context.Services`) and host extension APIs. Always keep host service references scoped properly and register reversible changes with `context.Register(...)` or clean them up in `IMod.DisposeAsync()`.

---

## 1. Exposing AI Tools (`ModChatPlugin` & `IChatPluginManager`)

To add native tools callable by Everywhere assistants (like `everywhere.everything`):

1. **Subclass `ModChatPlugin`** (pass a stable plugin slug, e.g. `"my_tool"` -> key becomes `"mod.my_tool"`):

```csharp
using System.ComponentModel;
using DynamicData;
using Everywhere.Chat.Permissions;
using Everywhere.Chat.Plugins;
using Everywhere.I18N;
using Tabler.Avalonia;

namespace Alice.MyTools;

public sealed class MyChatPlugin : ModChatPlugin
{
    public override IDynamicLocaleKey HeaderKey { get; } = new DirectLocaleKey("My Tool");
    public override IDynamicLocaleKey DescriptionKey { get; } = new DirectLocaleKey("Provides custom tool functions.");
    public override TablerIconKind? Icon => TablerIconKind.Tool;

    public MyChatPlugin() : base("my_tool")
    {
        _functionsSource.Add(new NativeChatFunction(GreetAsync, ChatFunctionPermissions.None));
    }

    [ChatFunction("greet_user")]
    [Description("Generates a friendly localized greeting for the specified name.")]
    private Task<string> GreetAsync(
        [Description("The user or target name to greet.")] string name,
        CancellationToken cancellationToken = default)
    {
        return Task.FromResult($"Hello from Alice.MyTools, {name}!");
    }
}
```

- **Permissions**: Pick the least-privileged `ChatFunctionPermissions` flag (`None`, `FileRead`, `FileAccess`, `NetworkAccess`, `ShellExecute`, etc.) so Everywhere's `ToolApproval` system prompts users accurately.
- **UI progress feedback**: Accept `[FromChatServices] IChatPluginDisplaySink displaySink` on tool methods when you need rich display blocks.

2. **Register & Dispose Safely** (notice how `EverythingMod` handles `Exit` vs. `Unload`!):

```csharp
private IModContext? _context;
private MyChatPlugin? _plugin;
private IAsyncDisposable? _pluginRegistration;

public ValueTask InitializeAsync(IModContext context, CancellationToken cancellationToken)
{
    _context = context;
    _plugin = new MyChatPlugin();
    _pluginRegistration = context.Services.GetRequiredService<IChatPluginManager>().RegisterChatPlugin(_plugin);
    context.Register(_pluginRegistration);
    return ValueTask.CompletedTask;
}

public async ValueTask DisposeAsync()
{
    if (_pluginRegistration is { } registration)
    {
        if (_context?.StopReason == ModStopReason.Exit)
        {
            await registration.DisposeAsync().ConfigureAwait(false);
        }
        else
        {
            // Remove plugin discovery on UI thread so Chat Plugins settings detach cleanly.
            await Dispatcher.UIThread.InvokeAsync(async () => await registration.DisposeAsync());
        }
    }

    _plugin?.Dispose();
    _pluginRegistration = null;
    _plugin = null;
    _context = null;
}
```

---

## 2. Persistent Settings & Mod Settings UI

Mods persist structured JSON settings inside `context.DataDirectory` using `context.OpenSettingsAsync(...)` (`Everywhere.Configuration`) and expose controls on the Mod Details page via `IModSettingsRegistry`.

### Step A: Observable Settings Model + `JsonSerializerContext`

- Inherit from `ObservableObject` (`CommunityToolkit.Mvvm.ComponentModel`) or implement `INotifyPropertyChanged`.
- **Reserved field**: Never name a serialized JSON property `"Version"` (case-insensitive)—`SettingsEngine` reserves `"Version"` for schema migration tracking.
- Always generate a dedicated `[JsonSerializable(typeof(MySettings))]` `JsonSerializerContext` so `System.Text.Json` never caches mod types on global `JsonSerializerOptions.Default`.

### Step B: Open Settings & Register UI in `InitializeAsync`

```csharp
var settings = new MySettings();
_settings = await context.OpenSettingsAsync(
        settings,
        new SemanticVersion(1),
        MySettingsJsonSerializerContext.Default.Options,
        new MySettingsDescriptors(), // ISettingsDescriptorProvider
        settingsFileName: "settings.json",
        cancellationToken: cancellationToken)
    .ConfigureAwait(false);

if (context.Services.GetService<IModSettingsRegistry>() is { } settingsRegistry)
{
    _settingsRegistration = settingsRegistry.Register(context, () => settings.SettingsItems);
}
```

### Step C: Orderly Teardown in `DisposeAsync`

1. First await `_settingsRegistration?.DisposeAsync()` (detaches UI controls and breaks bindings).
2. Stop any mod services that still write to `settings`.
3. In the `finally` block, `await _settings.DisposeAsync()` so pending changes flush to disk on **both** hot unload (`Unload`) and application exit (`Exit`).

---

## 3. Navigation Pages, Avalonia UI & Localization

### Adding a Main Window Navigation Item (`Everywhere.Mods.Sample` Pattern)

```csharp
await Dispatcher.UIThread.InvokeAsync(() =>
{
    var navigation = context.Services.GetRequiredService<MainViewModel>();
    context.Register(navigation.RegisterNavigationItem(new MyModPage()));
});
```

- `MyModPage` implements `IMainViewNavigationTopLevelItem`.
- **Styling & ShadUI**: Read **[UI Design & ShadUI Styling Guide](ui-and-shadui-styling.md)** before writing any AXAML or C# UI. It lists verified ShadUI color tokens, `TextBlock`/`Button`/`Badge`/`Card`/`Expander` style classes, `TablerIcon` sizing, `ChatWindow` density rules, and dynamic resource binding patterns in C#. Never use `FluentTheme` keys (`SystemControl*`) or instantiate `new ShadTheme()`.
- Note: Complex compiled `.axaml` requires building via `dotnet` (`Everywhere.Modding.Sdk`). Pure C# Avalonia controls work both in MSBuild projects and lightweight Roslyn environments.

### Registering `.resx` Localization

Register your mod's `.resx` resource assembly with `LocaleManager` and keep the handle in `context.Register(...)`:

```csharp
context.Register(
    LocaleManager.RegisterProvider(
        typeof(MyMod).Assembly,
        static () => new ResourceManagerLocaleResourceProvider(
            "Alice.MyMod.I18N.Strings",
            typeof(MyMod).Assembly)));
```

- Use `IDynamicLocaleKey` (`new DynamicLocaleKey(...)`, `FormattedDynamicLocaleKey`, `DirectLocaleKey`) in persistent UI state and `ModChatPlugin` headers/descriptions so switching Everywhere's UI language updates mod UI dynamically without reloading.

---

## 4. Registering Custom Web Search Providers (`IWebSearchEngineRegistry`)

Mods can register custom web search engines selectable in **Settings → Plugins → Web** and the chat quick-settings selector by implementing `IWebSearchEngineProvider` (or subclassing `ApiKeyWebSearchEngineProvider`, `OptionalApiKeyWebSearchEngineProvider`, or `ThirdPartyWebSearchEngineProvider`) and registering with `IWebSearchEngineRegistry`.

1. **Create a Connector (`IWebSearchEngineConnector` or `WebSearchClient<TResponse>`)**:
   - Subclass `WebSearchClient<TResponse>` (from `Everywhere.Web`) for standard REST APIs with a source-generated `JsonTypeInfo<TResponse>`, or implement `IWebSearchEngineConnector` directly for custom protocols (such as MCP over HTTP).
   - Never expose API keys in error messages or logs; surface upstream HTTP errors as `HttpRequestException` or localized `HandledException`.
2. **Create a Provider (`IWebSearchEngineProvider`)**:
   - Subclass `ApiKeyWebSearchEngineProvider` (required key) or `OptionalApiKeyWebSearchEngineProvider` (optional key) when reusing `Settings.Plugin.WebSearchEngine.ApiKeys` (`settings.Plugin.WebSearchEngine.ApiKeys`).
   - Supply a stable, non-empty provider `Id` without leading/trailing whitespace (`"Official"` is reserved and duplicate case-insensitive IDs are rejected).
   - Pass a `file:///` URI for `IconUrl` pointing to a packaged asset under `context.InstallationDirectory`, or `null` to display the host's default web search icon.
3. **Persist Settings & Dispose Safely**:
   - Open mod-owned settings directly on the provider (or a companion settings model) via `context.OpenSettingsAsync(...)` with a local `[GeneratedSettingsDescriptor]` and `[JsonSerializable]` context—never mutate `Settings.Plugin.WebSearchEngine.Providers` directly.
   - Register via `context.Services.GetRequiredService<IWebSearchEngineRegistry>().RegisterProvider(provider)`.
   - In `DisposeAsync()`, await the registration's `DisposeAsync()` on `Dispatcher.UIThread` when `StopReason != ModStopReason.Exit` (draining any in-flight `SearchAsync` calls and detaching UI bindings) **before** disposing `SettingsEngine<T>`.

```csharp
var hostSettings = context.Services.GetRequiredService<Settings>();
var provider = new MySearchEngineProvider(hostSettings.Plugin.WebSearchEngine.ApiKeys, iconUrl);

_settings = await context.OpenSettingsAsync(
        provider,
        new SemanticVersion(1),
        MySearchJsonSerializerContext.Default.Options,
        new MySearchSettingsDescriptors(),
        cancellationToken: cancellationToken)
    .ConfigureAwait(false);

_registration = context.Services.GetRequiredService<IWebSearchEngineRegistry>().RegisterProvider(provider);
```

---

## 5. Extending `ChatWindow` via Official `everywhere.api`

Whenever your mod adds actions, overlays, banners, tabs, or behaviors to `ChatWindow`, **use the official `everywhere.api` mod first** instead of walking visual trees, hooking private code-behind, or patching with `MonoMod.RuntimeDetour`:

1. **Declare one line in `.csproj`** (automatically resolves `Everywhere.Mods.Api.dll` + `Everywhere.Mods.Api.xml` from `$(EverywhereHost)`):

```xml
<ItemGroup>
  <EverywhereModDependency Include="everywhere.api" />
</ItemGroup>
```

2. **Await `Dispatcher.UIThread.InvokeAsync(...)` inside `InitializeAsync`** so every returned handle (including any subscribed event unsubscriptions) is registered deterministically with `context.Register(...)` before startup completes:

```csharp
using Avalonia.Threading;
using Everywhere.I18N;
using Everywhere.Modding.Abstractions;
using Everywhere.Mods.Api;
using Tabler.Avalonia;

await Dispatcher.UIThread.InvokeAsync(() =>
{
    if (!EverywhereApi.TryGetChat(out var chat))
    {
        return;
    }

    // 1. Add a Chrome-style TitleBar extension button (user-pinnable & width-overflow aware)
    context.Register(chat.UI.Contribute(
        ChatSlotIds.TitleBarExtensions,
        new ChatActionContribution
        {
            Id = "alice.my-mod.quick-action",
            TitleKey = new DirectLocaleKey("Quick Action"),
            IconKind = TablerIconKind.Sparkles,
            Command = myCommand
        }));

    // 2. Open a custom workspace tab in the full-height symmetrical right sidebar
    context.Register(chat.RightSidebar.OpenTab(
        new ChatRightSidebarTabDescriptor
        {
            Id = "alice.my-mod.inspector",
            TitleKey = new DirectLocaleKey("Inspector"),
            IconKind = TablerIconKind.LayoutSidebarRight,
            ContentFactory = _ => ChatSurfaceViewLease.Create(new MyInspectorView())
        },
        shouldActivate: false));
}, DispatcherPriority.Normal, cancellationToken);
```

3. **Core Surfaces & Capabilities (`Everywhere.Mods.Api`)**:
   - **Four-Level Reversible Slots (`IChatUIRegistry`, `ChatSlotIds`)**:
     1. `Contribute` (`Before`/`After`/`AtOrder`) across `titlebar.extensions`, `titlebar.actions`, `left-sidebar.header`, `left-sidebar.footer`, `right-sidebar.actions`, `right-sidebar.footer`, `composer.above`, `composer.leading`, `composer.trailing`, `stage.overlay`, `empty-state.footer`, and `transcript.message.footer`.
     2. `ContributeMenuItem` / `ContributeFlyoutSection` for `composer.attachments.menu` and `composer.context-usage.flyout`.
     3. `OverrideSlot` for priority-stacked non-destructive replacement of built-in or mod slots (including `builtin.empty-state`, `builtin.empty-state.avatar`, and `builtin.empty-state.strategies`).
     4. `DecorateSlot` (plus `TryGetSlotControl` / `TryGetZoneHost`) for live realized-control inspection and symmetric cleanup.
   - **Full-Height Dual Sidebars**: `RegisterLeftSidebarPanel` (`left-sidebar.content`) and `IChatRightSidebar` (`OpenTab`, `ActivateTab`, `CloseTab`, `RegisterTabTemplate`, closable/keep-alive tabs, inline/overlay adaptive transitions).
   - **Window & Multi-Surface Control**: `IChatWindowController` (`Morphology`, `MorphologyChanged`, `MinimizeToTaskbar`, `SetLeftSidebarOpened`, `SetRightSidebarOpened`) and `IChatSurfaceProjector` (`MountZone` onto external floating/capsule shells).
   - **Ground-Truth Self-Inspection**: After building once, read the extracted `Everywhere.Mods.Api.xml` and `README.md` under `obj/.../everywhere-mod-deps/` for exact XML docs, slot constants, and options, and remember to register unsubscribe disposables in `context.Register(...)` if you subscribe to `IChatRightSidebar.TabClosed`, `ActiveTabChanged`, `IsOpenedChanged`, or `IChatWindowController.MorphologyChanged`.

---

## 6. Custom Durable Chat Attachments (`ModAttachment` & `IModAttachmentRegistry`)

Use **`ModAttachment`** whenever a mod needs to attach structured context (such as a slash-command skill reference, MCP selection, or custom metadata chip) to user messages, drafts, pending queues, or tool results.

`ModAttachment` is a **host-owned** `[MessagePackUnion(4, typeof(ModAttachment))]` type. Because the host owns the serialized envelope, persisted chat histories, drafts, and queued messages continue to load and degrade gracefully even if the contributing mod is disabled, uninstalled, or missing on another device.

### Key Contracts

- **`IModAttachmentRegistry`** (host DI singleton):
  - `Register(IModContext context, IModAttachmentHandler handler)` → returns `IAsyncDisposable` (pass to `context.Register(...)`).
  - `GetTypeId(IModContext context, string localTypeId)` → formats `{modId}:{localTypeId}` (`localTypeId` must be non-empty, with no whitespace or `:`).
  - `TryGetHandler(string? typeId, out IModAttachmentHandler? handler)` and `Changed` event (`ModAttachmentRegistryChangedEventArgs`).
- **`ModAttachmentHandler<TPayload>`** (preferred typed base class) / **`IModAttachmentHandler`**:
  - `LocalTypeId`: mod-local identifier (e.g., `"skill"` → `"alice.slash:skill"`).
  - `CurrentPayloadVersion`: schema version stamped on new attachments (defaults to `1`).
  - `SerializerOptions`: **override to return your mod's `[JsonSerializable]` `JsonSerializerContext.Default.Options`** so `System.Text.Json` never caches mod types on global options.
  - `Create(IModContext, IDynamicLocaleKey headerKey, TablerIconKind icon, TPayload payload, string? fallbackPrompt = null, string? deduplicationKey = null, bool isEphemeralInDraft = false)`: builds a scoped `ModAttachment`.
  - `PrepareAsync(ModAttachment, TPayload, ModAttachmentPrepareContext, CancellationToken)`: runs before sending the user message to the model. Queue durable updates atomically via `UpdatePayload(context, newPayload)` and `context.SetFallbackPrompt(...)`.
  - `BuildModelContent(ModAttachment, TPayload, IList<MEAI.AIContent>)`: projects model-facing content for both user attachments and tool-returned `ModAttachment`s. If no handler is registered or the handler throws, the host automatically emits `FallbackPrompt` wrapped in `<Attachment type="...">`.
  - `GetSummaryText(ModAttachment, TPayload)`: concise text used for automatic title generation, tool approval facts, and tool result text (returning `null` falls back to `HeaderKey`).
  - `CreateContent(ModAttachment, TPayload, ModAttachmentViewContext)`: optional Avalonia `Control` placed inside the host-owned chip frame (`ModAttachmentContentHost`). Returning `null` renders the host icon and header. Implement `IDisposable` on any custom control that holds subscriptions or bitmaps—the host detaches, disposes, and restores the fallback chip on hot unload, and remounts it on hot reload.

### Mandatory Constraints

- **Compact UTF-8 JSON payloads only**: Store structured metadata and references in `TPayload`. Save large files, images, or binary blobs via `IBlobStorage` or `context.DataDirectory` and store only their key/path in the payload.
- **Host-owned `HeaderKey`**: `ModAttachment` rejects collectible mod-defined `IDynamicLocaleKey` implementations in its constructor. Always pass a host-owned key (`DirectLocaleKey`, `DynamicLocaleKey`, `FormattedDynamicLocaleKey`, `AggregateDynamicLocaleKey`, or `JsonDynamicLocaleKey`).
- **Adding attachments**:
  - From UI or slash-command handlers: call `ChatWindowViewModel.TryAddAttachment(attachment)` (enforces `MaxChatAttachmentCount` and scoped `(TypeId, DeduplicationKey)` deduplication; `isEphemeralInDraft: true` drops unsent chips when restoring drafts/queues across restarts).
  - From AI tools: return a `ModAttachment` directly from a `ModChatPlugin` method.

### End-to-End Recipe

```csharp
using System.Text.Json;
using System.Text.Json.Serialization;
using Everywhere.Chat;
using Everywhere.I18N;
using Everywhere.Modding.Abstractions;
using Tabler.Avalonia;
using MEAI = Microsoft.Extensions.AI;

public sealed record SkillChipPayload(string SkillId, string? ResolvedBody = null);

[JsonSerializable(typeof(SkillChipPayload))]
internal sealed partial class SkillChipJsonContext : JsonSerializerContext;

public sealed class SkillAttachmentHandler : ModAttachmentHandler<SkillChipPayload>
{
    public override string LocalTypeId => "skill";

    protected override JsonSerializerOptions SerializerOptions => SkillChipJsonContext.Default.Options;

    protected override ValueTask PrepareAsync(
        ModAttachment attachment,
        SkillChipPayload payload,
        ModAttachmentPrepareContext context,
        CancellationToken cancellationToken)
    {
        var body = LoadSkillBody(payload.SkillId);
        UpdatePayload(context, payload with { ResolvedBody = body });
        context.SetFallbackPrompt(body);
        return ValueTask.CompletedTask;
    }

    protected override void BuildModelContent(
        ModAttachment attachment,
        SkillChipPayload payload,
        IList<MEAI.AIContent> contents)
    {
        contents.Add(new MEAI.TextContent($"<skill id=\"{payload.SkillId}\">\n{payload.ResolvedBody}\n</skill>"));
    }

    protected override string GetSummaryText(ModAttachment attachment, SkillChipPayload payload) =>
        $"Skill: {payload.SkillId}";

    private static string LoadSkillBody(string skillId) => $"Instructions for {skillId}";
}

// Inside IMod.InitializeAsync:
var attachmentRegistry = context.Services.GetRequiredService<IModAttachmentRegistry>();
var handler = new SkillAttachmentHandler();
context.Register(attachmentRegistry.Register(context, handler));

// Later, when inserting into the active chat composer:
var attachment = handler.Create(
    context,
    new DirectLocaleKey("DeepWiki"),
    TablerIconKind.Sparkles,
    new SkillChipPayload("deepwiki"),
    fallbackPrompt: "Use skill deepwiki.",
    deduplicationKey: "deepwiki");
chatWindowViewModel.TryAddAttachment(attachment);
```

---

## 7. Extending the Chat Tool Ruleset Pipeline (`IChatToolRulesetRegistry`)

Use **`IChatToolRulesetRegistry`** to dynamically enable, disable, whitelist, or blacklist plugins or individual tool functions for a chat run (for example, scoping available MCP tools from attached `ModAttachment`s) **without** detouring `ChatPluginManager.CreateScopeAsync` or `ChatService.BuildRunServicesAsync`.

### Evaluation Order & Contracts

- **`ChatToolRulesetOrder`** (later contributors override earlier ones):
  - `Assistant = -300` — built-in custom assistant tool enablement rules.
  - `Strategy = -200` — built-in strategy-scoped rules from `UserStrategyChatMessage`.
  - `Default = 0` — default order for mod contributors.
  - `ContextRestriction = 1000` — built-in context restrictions (such as nested subagent recursion limits). Keep mod contributors below `ContextRestriction` unless intentionally overriding recursion guards.
- **`ChatToolRulesetContext`**: `(AssistantConfiguration Configuration, ChatContext ChatContext, ChatMessageNode OwnerNode, CustomAssistant? CustomAssistant)`, plus computed `UserMessage` (`OwnerNode.Turn?.UserNode.Message as UserChatMessage`).
- **`IChatToolRulesetContributor`**: defines `int Order => ChatToolRulesetOrder.Default;` and `IToolRulesets? GetRulesets(ChatToolRulesetContext context);` (return `null` to abstain).
- **`IToolRulesets`**: implement `GetPluginRule(IChatPluginKey plugin)` and `GetFunctionRule(IChatPluginKey plugin, ChatFunction function)`. Return `null` for plugins/functions you do not wish to override so earlier rules remain intact.
- **Fault isolation & hot unload**: `IChatToolRulesetRegistry.Register(...)` returns an `IAsyncDisposable` handle—register it with `context.Register(...)` for immediate removal on unload. Exceptions thrown by a contributor are isolated so remaining contributors continue to evaluate.

### Recipe: Filtering MCP Tools from Attached `ModAttachment`s

```csharp
using Everywhere.Chat;
using Everywhere.Chat.Plugins;
using Everywhere.Modding.Abstractions;

var rulesetRegistry = context.Services.GetRequiredService<IChatToolRulesetRegistry>();
var mcpTypeId = context.Services.GetRequiredService<IModAttachmentRegistry>().GetTypeId(context, "mcp");

context.Register(rulesetRegistry.Register(
    context,
    rulesetContext =>
    {
        var selected = rulesetContext.UserMessage?.Attachments
            .OfType<ModAttachment>()
            .Where(item => item.TypeId == mcpTypeId && !string.IsNullOrEmpty(item.DeduplicationKey))
            .Select(item => item.DeduplicationKey!)
            .ToHashSet(StringComparer.Ordinal);

        return selected is { Count: > 0 } ? new SelectedMcpRulesets(selected) : null;
    },
    order: ChatToolRulesetOrder.Default));

sealed class SelectedMcpRulesets(HashSet<string> allowed) : IToolRulesets
{
    public bool? GetPluginRule(IChatPluginKey plugin) =>
        plugin.Key.StartsWith("mcp.", StringComparison.Ordinal) ? allowed.Contains(plugin.Key) : null;

    public bool? GetFunctionRule(IChatPluginKey plugin, ChatFunction function) => null;
}
```

---

## 8. Custom Chat Strategies & Activation Hooks (`IStrategyRegistry`, `IStrategyProvider`, `IStrategyHook`)

Use **`IStrategyRegistry`** (host DI singleton) to register blank-chat starter cards, context-aware prompt strategies, and Avalonia-style activation hooks—all dynamically reversible for clean hot unload.

### Key Contracts

- **`IStrategyRegistry`**:
  - `RegisterProvider(IStrategyProvider provider)` → returns an idempotent `IDisposable` handle (pass to `context.Register(...)`). If `provider` also implements `IStrategyHook`, it is automatically registered as a hook and unregistered atomically on disposal (reference-deduplicated).
  - `RegisterHook(IStrategyHook hook)` → registers a standalone interceptor or observer hook returning an idempotent `IDisposable`.
  - `Changed` event → raised outside the registry lock whenever providers or hooks are registered/removed so `ChatWindowViewModel` refreshes visible strategies live. Subscribers must not assume UI thread affinity.
- **Conditions for blank-chat & plugin-aware starters**:
  - Blank chat (0 attachments): `new NotCondition { Inner = new HasAttachmentsCondition { MinCount = 1 } }`.
  - Plugin capability gate: `new PluginEnabledCondition { PluginKey = "mod.my-plugin" }` (or `"builtin.web"`, `"builtin.file_system"`). Combine via `CompositeCondition.And(...)`.
- **`IStrategyHook` activation pipeline** (ordered by `Priority` descending; equal priority preserves registration order via stable ordering):
  - `StrategyHookPriority.Intercept = 1000` (pre-activation interceptors, validators, rewriters)
  - `StrategyHookPriority.Default = 0` (action-backed strategy handlers)
  - `StrategyHookPriority.Observe = -1000` (logging/analytics observers)
  - `OnActivateAsync(Strategy strategy, IStrategyActivationContext context, CancellationToken)`: set `context.IsHandled = true` to stop propagation to normal hooks and suppress the host's default attach-to-draft behavior.
  - `ShouldInvokeWhenHandled => false`: override to `true` (analogous to Avalonia `handledEventsToo`) for observers that must run even after an earlier hook marks the activation handled.
  - Exceptions thrown by individual hooks are caught and logged by `StrategyEngine` so one faulty mod cannot break built-in strategies or sibling hooks.
- **`IStrategyActivationContext`** exposes safe high-level actions: `IsHandled`, `PickVisualElementAsync`, `TakeScreenshotAsync`, `SelectStrategy`, `SetInputText`, `FocusInput`, and `SubmitAsync` (respects `CanSendMessage`).

### Hot-Unload & Identity Rules

- **Keep `Strategy` pure data**: `Strategy` is a `[MessagePackObject]` stored in chat history; never capture mod delegates or mod-defined `IStrategyCondition` / `IDynamicLocaleKey` types inside persisted snapshots. Use host-owned condition and locale-key types (`CompositeCondition`, `NotCondition`, `HasAttachmentsCondition`, `PluginEnabledCondition`, `DynamicLocaleKey`, `DirectLocaleKey`).
- **Match by `strategy.Id`, never `ReferenceEquals`**: `StrategyRegistry` copies returned records via `s with { Id = $"{p.Namespace}.{s.Id}", ConfigurationId = $"{p.Namespace}.{p.Id}.{s.Id}" }`. Always match hooks by `strategy.Id` (or `ConfigurationId`), tool rulesets, or priority rather than object identity.
- **Pair with `everywhere.api` empty-state UI slots** when needed: use `ChatSlotIds.EmptyStateFooter` for lightweight badges/actions below the starter cards, `ChatSlotIds.BuiltInEmptyStateAvatar` to customize the hero avatar inside the `MotionPanel`, or `ChatSlotIds.BuiltInEmptyState` / `BuiltInEmptyStateStrategies` for full overrides and decorations.

### End-to-End Recipe

```csharp
using Everywhere.I18N;
using Everywhere.StrategyEngine;
using Everywhere.StrategyEngine.Conditions;
using Microsoft.Extensions.DependencyInjection;
using Tabler.Avalonia;

// Register inside IMod.InitializeAsync:
var strategyRegistry = context.Services.GetRequiredService<IStrategyRegistry>();
context.Register(strategyRegistry.RegisterProvider(new ClipboardStarterProvider()));

sealed class ClipboardStarterProvider : IStrategyProvider, IStrategyHook
{
    private const string LocalId = "ask-clipboard";
    private const string QualifiedId = "mod.ask-clipboard";

    public string Id => "clipboard-starter";
    public string Namespace => "mod";

    public IEnumerable<Strategy> GetStrategies() =>
    [
        new()
        {
            Id = LocalId,
            NameKey = new DirectLocaleKey("Ask about clipboard"),
            DescriptionKey = new DirectLocaleKey("Start a chat from whatever you copied last"),
            Icon = TablerIconKind.ClipboardText,
            Priority = 15,
            Condition = CompositeCondition.And(
                new NotCondition { Inner = new HasAttachmentsCondition { MinCount = 1 } },
                new PluginEnabledCondition { PluginKey = "mod.my-plugin" })
        }
    ];

    public ValueTask OnActivateAsync(
        Strategy strategy,
        IStrategyActivationContext context,
        CancellationToken cancellationToken = default)
    {
        if (!string.Equals(strategy.Id, QualifiedId, StringComparison.Ordinal))
        {
            return ValueTask.CompletedTask;
        }

        context.IsHandled = true;
        context.SetInputText("Summarize what I just copied.");
        context.FocusInput();
        return ValueTask.CompletedTask;
    }
}
```

---

## 9. Consuming Dependencies & Designing Extensible Mod APIs

Built-in and community mods can expose public C# APIs or drop-in data folders for other mods to build upon. Because Everywhere loads each mod from its own catalog and package, **the authoritative specification for any specific mod's API lives in that mod's own `README.md` and packaged `.xml` doc comments**, not in this general SDK guide.

### Consuming Another Mod's API

1. **Inspect the Target Mod's `README.md` & `mod.json`**: Check its exact `Id`, compatible version range, public types, and any non-code extension directories (such as custom JSON folders under its `DataDirectory`).
2. **Declare the Dependency in `.csproj`**:
   ```xml
   <ItemGroup>
     <!-- Built-in mod from $(EverywhereHost) -->
     <EverywhereModDependency Include="everywhere.themes" />

     <!-- Or explicit sibling Project / Package path for third-party dependencies -->
     <EverywhereModDependency Include="vendor.provider-mod"
                              Version="[1.0.0,2.0.0-0)"
                              Package="$(VendorProviderPackage)" />
   </ItemGroup>
   ```
   - `Everywhere.Modding.Sdk` automatically supplies the compile-time `<Reference Private="false" />` + `.xml` docs during build, stages dependencies for `dotnet test`, and excludes dependency binaries from your `.zip`. At runtime `ModEngine` loads dependencies before your mod and resolves their exported assemblies across `AssemblyLoadContext` boundaries.
3. **Register & Clean Up Handles**:
   - Pass any returned `IDisposable` or `IAsyncDisposable` handle (and any API event unsubscription handle) directly to `context.Register(...)` so disabling or unloading your mod automatically revokes your contribution without pinning your `AssemblyLoadContext`.
4. **Isolate Optional Dependencies (`Optional="true"`)**:
   - Always check `context.Mods.IsAvailable("vendor.provider-mod")` before calling into it.
   - Keep code referencing optional dependency types inside a separate class or `[MethodImpl(MethodImplOptions.NoInlining)]` helper (annotated with `[RequiresMod("vendor.provider-mod")]` for documentation clarity) so the JIT does not attempt to load missing assemblies when the dependency is absent.

### Designing Your Own Extensible Mod API

When publishing a library or platform mod intended for downstream mods to extend:
- Enable `<EverywhereModIncludeXmlDocumentation>true</EverywhereModIncludeXmlDocumentation>` in your `.csproj` so your packaged `.zip` ships compiler `.xml` docs for downstream IDE/agent consumption.
- Keep registration methods static or host-service-backed, validate arguments eagerly, and **return an opaque `IDisposable` or `IAsyncDisposable` token** rather than asking consumers to call `Unregister(instance)`.
- Store only lightweight metadata or weak/removable entries so disposing the returned token removes every reference to the consumer mod's types, delegates, and `AssemblyLoadContext`.
- Notify subscribers via clean events (`Changed`) and document your mod ID, required `<EverywhereModDependency Include="..." />` snippet, and minimal registration example in your mod's `README.md`.

---

## 10. Advanced / Non-Public Host Integration

When documented public APIs cannot yet express a needed behavior, choose the **least invasive** integration mechanism and keep every runtime side effect strictly reversible:

### Escalation Order

1. **Public host APIs, `everywhere.api`, DI services, and cross-mod dependencies**: Always prefer `everywhere.api` (`ChatSlotIds`, `DecorateSlot`, `TryGetSlotControl`, `TryGetZoneHost`, `IChatRightSidebar`, `IChatWindowController`), `context.Services`, official registries, or another mod's public API first.
2. **Avalonia logical/visual tree, `Styles`, and `ResourceDictionary` overrides**: For UI adjustments, prefer attaching styles, attached behaviors, or tree queries cleanly over patching UI methods.
3. **Targeted non-public member access**:
   - Standard .NET reflection (`BindingFlags.NonPublic`) for infrequent setup lookups (avoid polluting shared caches such as `JsonSerializerOptions.Default`).
   - **`[UnsafeAccessor]`** (.NET 8+) for zero-overhead, trim-friendly access to known non-public fields, properties, or methods when hot paths matter.
   - Compile-time **`IgnoresAccessChecksTo`** (for example via an `IgnoresAccessChecksTo` / `InternalsVisibleTo`-style source/attribute generator) when calling `internal` host members (`Everywhere.Core`, etc.) cleanly from typed C# code.
4. **Runtime method or IL detouring (`MonoMod.RuntimeDetour`)**: Reach for `Hook` or `ILHook` only when intercepting or altering existing host execution behavior is strictly required.

### Preserving Reversibility & Hot Reload with `MonoMod.RuntimeDetour`

Verified practice shows that `MonoMod.RuntimeDetour` **can cleanly reverse its side effects and support hot reload** when managed properly:

- **Use the host-provided `MonoMod.RuntimeDetour` (do NOT bundle or ILRepack it)**: `Everywhere.Core` ships `MonoMod.RuntimeDetour` in the host's non-collectible `Default` `AssemblyLoadContext`, and `EverywhereImportHost` imports its compile-time reference automatically. Never bundle, copy, or ILRepack `MonoMod.RuntimeDetour` (or its `MonoMod.*` transitive assemblies) into your mod `.zip`—loading MonoMod inside a collectible mod ALC fails during proxy generation (`Resolving to a collectible assembly is not supported`), can introduce assembly reference cycles, and conflicts with shared host detour coordination.
- **Clear contextual reflection when creating hooks (`EnterContextualReflection(null)`)**: `ModActivation.InvokeAsync` executes `IMod.InitializeAsync` inside `owner.EnterContextualReflection()` pointing at the mod's collectible `AssemblyLoadContext`. When MonoMod creates a `Hook` or `ILHook` on a host method (especially an `async` method), it emits a `MethodBuilder` dynamic source-clone assembly (`DMDASM.*.MethodBuilder`) into `AssemblyLoadContext.CurrentContextualReflectionContext` and caches it permanently inside static `DetourManager.detourStates`. Without clearing contextual reflection, that dynamic assembly lands inside the mod's collectible ALC and pins it forever (`CollectionUnconfirmed`) even after the `Hook` is disposed. Always wrap hook creation like this instead of hacking private `DetourManager.detourStates` fields via reflection:

```csharp
using System.Runtime.Loader;
using MonoMod.RuntimeDetour;

using (AssemblyLoadContext.EnterContextualReflection(null))
{
    context.Register(new Hook(targetMethod, detourDelegate));
}
```

- Keep references to every created `Hook` / `ILHook` (`IDisposable`) and pass them (or a composite disposable) to `context.Register(...)`—or dispose them deterministically in `DisposeAsync()` when `context.StopReason == ModStopReason.Unload`.
- Never store strong references to mod instances, delegates, or types inside host-side static dictionaries or uncollected closures; clear any temporary static delegate slots upon disposal.

### Mandatory Boundaries & Compatibility Caveats

- **Platform integrity red lines**: Never use reflection, `[UnsafeAccessor]`, `IgnoresAccessChecksTo`, or `MonoMod.RuntimeDetour` to modify, conceal, spoof, intercept, replace, or bypass any of the **5 protected subsystems** in [Mod Ecosystem & Acceptable Use Policy Section 6](mod-policy-and-guidelines.md#6-platform-integrity-and-security-boundaries) (Account/Auth, Cloud Sync, Official Model Gateway, Mod Verification/Signing, and Official Links/Attribution/Sponsorship).
- **Licensing boundary**: Remember that interacting beyond Everywhere's documented public interfaces may fall outside the scope of the GNU AGPLv3 Mod Interface Additional Permission (see Policy Section 2.3 and Section 6).
- **Version pinning & graceful fallback**: Non-public host members carry no backward-compatibility guarantee across releases. Restrict `<EverywhereHostVersion>` to the verified host range and fail cleanly when an expected internal member or signature changes.
- **Suggest upstream APIs**: If a missing public extension point or host/Avalonia limitation forces non-public workarounds (or blocks clean hot unload), consider opening an Issue or PR on `Sylinko/Everywhere`.
