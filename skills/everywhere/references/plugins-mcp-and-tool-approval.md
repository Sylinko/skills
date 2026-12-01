# Everywhere Built-in Plugins, MCP Tools & Tool Approval

## 1. Built-in Chat Plugins & Functions

Everywhere organizes tools into `BuiltInChatPlugin` modules. In Strategy files (`.strategy.md`) and `PluginSettings`, plugins are addressed by their plugin key (e.g., `builtin.file_system` or `file_system`). Built-in plugins do not have global on/off switches; all built-in plugins remain registered and can be disabled or customized per assistant under **Custom Assistants → Tool Settings** (`ToolEnablementRulesets`).

The exposed tool set is **not a static list**. `ChatPluginManager.CreateScopeAsync` recomputes it for every turn and every nested child scope: plugin-level rules first (`IsPluginAllowed`), then `GetAvailableFunctionsAsync` (which may swap a tool implementation according to the active model's capabilities), then per-function rules (`FilterFunctions`). Global `ToolEnablementRulesets` may only disable individual functions on MCP plugins; built-in functions are disabled per assistant. See [§5](#5-tool-rule-keys--priority) for rule keys and merge priority.

### 1.1 `essential` (Essential Plugin)
Core agent orchestration, image inspection, and session job tools:
`run_subagent`, `manage_todo`, `ask_user_question` and `manage_background_jobs` declare `ChatFunctionPermissions.None`; `view_image` declares `FileRead`.
- **`run_subagent`**: Launches an isolated, stateless nested agent (`chatContext.CreateNested(title)`) that has access to the same tools except `run_subagent`, `ask_user_question`, and `manage_background_jobs`.
  - Parameters: `prompt` (detailed instructions), `title` (concise task title), `specialization` (`"default"` or `"image-understanding"`).
  - Opts into session backgrounding (`supportsBackgrounding`), so a long-running subagent can be detached and resumed via `<background-job>` wake messages.
- **`manage_todo`**: Manages a structured task list in the chat UI (`Reset`, `Update`, `Read`, `Clear`).
- **`ask_user_question`**: Presents an interactive question card in the chat UI and waits for the user's answer.
- **`view_image`** (`FileRead`): Dynamically resolves via `GetAvailableFunctionsAsync` based on the active model's `InputModalities`: for multimodal models it injects normalized `ChatImage` frames directly into context; for text-only models it delegates analysis to the `ImageUnderstanding` system assistant.
  - Mechanically this is two pre-built `NativeChatFunction` instances (`_directViewImageFunction` / `_delegatedViewImageFunction`); the capability check only decides which one enters the snapshot.
- **`manage_background_jobs`**: Inspects (`list`), reads live output from (`output`), or cancels (`stop`) detached background jobs (`bg-N`) started during the session. Finished background jobs notify the chat automatically via `<background-job>` wake messages.
  - Declares `supportsParallelInvoke` and `ToolOutputSpillOptions.Unlimited` (job output is paged by the tool itself, never spilled).

### 1.2 `visual_context` (Visual Context Plugin)
Inspects, captures, queries, and acts on the live desktop accessibility / UI Automation graph:
- **`list_windows`** (`ScreenRead`): Lists current top-level windows and returns integer visual element IDs for subsequent calls.
- **`capture_visual_element`** (`ScreenRead`): Captures a bitmap screenshot of a specific visual element by ID.
- **`query_visual`** (`ScreenRead`): Traverses or queries the live visual graph around target elements using Everywhere's bounded Weighted BFS Snapshot & Build pipeline.
- **`read_visual_text`** (`ScreenRead`): Paged UTF-16 text reading from a visual element (supports positive and negative offsets).
- **`execute_visual_actions`** *(Experimental, `ScreenAccess`)*: Executes UI Automation actions (click, invoke, focus, set value, key press, selection) on retained visual element targets, gated by internal consent.
  - It registers `permissionConsentHook: BypassPermissionConsentHook` ("Always allow. Handled in tool"), so the outer `ScreenAccess` gate never prompts; each actionable batch is consented by the tool's own `RequestConsentAsync` instead. See [§4](#4-tool-approval-architecture-ask-auto-fullaccess).
- All five functions declare `ToolOutputSpillOptions.Unlimited`.
- Only `execute_visual_actions` is flagged `IsExperimental` (UI warning badge); the other four are ordinary tools.

### 1.3 `file_system` (File System Plugin)
Unified local file operations delegated through `FileHandlerContextFactory` (`LocalFileHandler`, `TextFileHandler`, `BinaryFileHandler`, `PdfFileHandler`):
- **`search_files`** (`FileRead`): Regex search for file/directory names under `path` (`filePattern`, `skip`, `maxCount`; 20s timeout; ignores common build/hidden folders).
- **`search_file_content`** (`FileRead`): Regex content search across text files.
- `search_files` / `search_file_content` bound regex evaluation with a 3s `RegexTimeout` on top of the 20s cancellation, and clamp `maxCount` to `0..1000`.
- **`read_file`** (`FileRead`): Reads lines from text files, extracts text from PDFs (`PdfPig`), or reads formatted binary hex dumps. Declares `ToolOutputSpillOptions.Unlimited`, so long files are never silently truncated into `.outputs/`.
- **`apply_patch`** (`FileAccess`): Applies multi-file unified/hunk patches (`PatchParser`, `PatchHunkMatcher`, `PatchReviewSession`, `PatchCommitter`). Gathers user/auto approval decisions across affected files before committing.
  - It also registers `permissionConsentHook: BypassPermissionConsentHook`, so its declared `FileAccess` permission raises **no** outer prompt. `PatchReviewSession` is the only approval surface and must cover every affected file before `PatchCommitter` writes. Do not assume the outer gate protects these writes.
- **Trusted Path Whitelist (`FileSystemSettings`)**: Users configure ordered glob/path rules (drag-to-reorder priority in **Tools → Permissions & Approval**) to pre-allow or restrict file operations.

### 1.4 `terminal` (Terminal Plugin)
Cross-platform PTY-backed shell execution (`Porta.Pty`):
- **`execute_in_terminal`** (`ShellExecute`, `canBypassApproval: false` for static bypass rules):
  - `canBypassApproval: false` means no persistent or session bypass rule can ever be recorded; every command is re-consented. It also opts into `supportsBackgrounding`.
  - Detects the configured shell (`pwsh`, `Windows PowerShell`, `zsh`, `bash`, `sh`).
  - Uses **Rich Strategy (OSC 633 shell integration)** when available to track command boundaries (`A`/`B`/`C`/`D;exitCode`) and falls back to **None Strategy** otherwise.
  - Streams evicted scrollback lines and completion tail lines through `ITerminalOutputSink` directly into `ToolOutputWriter` (spilling long runs to `.outputs/`). Commands exceeding the foreground budget automatically detach into `ChatBackgroundJobManager` and resume via `<background-job>` wake notifications.
  - Note for PowerShell: Chain single-line commands with `;` rather than `&&` when Windows PowerShell 5.1 compatibility is required.

### 1.5 `web` (Web Plugin)
Public internet search and webpage extraction:
- **`web_search`** (`NetworkAccess`): Queries the configured `WebSearchEngineProviderId` (*Official*, *AnySearch*, *Bocha*, *Brave*, *Google*, *Jina*, *Keenable*, *SearXNG*, *Serply*, *Tavily*, *UniFuncs*). Configure the provider under **Tools → Built-in → Web**. Declares `supportsParallelInvoke`.
- **`web_extract`** (`NetworkAccess`): Loads and extracts clean Markdown/readable text from a URL via `IWebBrowserHost` / AngleSharp / ReverseMarkdown. Declares `ToolOutputSpillOptions.Markdown`, so oversized pages spill as a `.md` file instead of raw text.

### 1.6 `officecli` (OfficeCLI Plugin)
Built-in zero-dependency binary for creating, inspecting, and editing `.docx`, `.xlsx`, and `.pptx` files:
- **`officecli`** (`FileAccess`, `isDefaultBypassApproval: true`):
  - Before invoking `officecli`, the agent MUST call `read_file` on the bundled `OfficeCLI/SKILL.md` path shown in `<skills>` to learn the L1 (`view`/`get`/`query`/`validate`) → L2 (`add`/`set`/`remove`/`move`/`swap`/`batch`) → L3 (`raw`/`raw-set`) command syntax.

### 1.7 Platform-Specific Built-in Plugins
- **Windows — `everything`** (`EverythingPlugin`):
  - **`search_files`** (`FileRead`): Integrates with Voidtools Everything (`EverythingNet`) for instant NTFS filename search. Automatically shuts down its managed Everything process after 5 minutes of inactivity and registers with `IWatchdogManager`.
- **Linux — `fdfind`** (`FdFindPlugin`):
  - **`search_files`** (`FileRead`): Fast filename search backed by `fd` / `fdfind` (resolved dynamically against `PATH`).
- **macOS — `system`** (`SystemPlugin`):
  - Native macOS app integrations: **`manage_reminders`**, **`manage_calendar`**, **`send_email`**, **`open_maps`**, **`manage_notes`**, **`open_url`** (`NetworkAccess`), and **`execute_applescript`** (`ShellExecute`).

---

## 2. MCP (Model Context Protocol) Integration

Everywhere supports connecting external MCP servers (`Settings.Plugin.McpChatPlugins`, keyed by `Guid`):
- **Transports** (`McpTransportConfiguration`):
  - **Stdio**: Launches a local command with arguments, working directory, and environment variables (supervised so child processes do not leak).
  - **HTTP / SSE**: Connects to remote or local HTTP MCP endpoints with custom HTTP headers configured via the shared `HttpHeaderEditor`.
- **Lifecycle & Per-Tool Policies**: Managed by `ManagedMcpClient` and exposed as `ManagedMcpClientTool` instances inside `ChatPluginManager`. Per-tool policy is two **independent** axes, not one enum:
  - **Enablement** — `Disabled` / `Enabled`, stored in `ToolEnablementRulesets` as a boolean per `f:<plugin>/<function>` key. Disabled tools are filtered out in `ChatPluginManager.FilterFunctions` and never reach the model's declarations.
  - **Approval** — `Require Approval` / `Bypass Approval`, stored in `ToolBypassApprovalRulesets`. `Require Approval` is the absence of a `true` rule (or an explicit `false`); it asks, it does not deny.
  - MCP plugins are the only plugins whose individual functions can be toggled globally; built-in functions are toggled per assistant.
  - Editing or removing a server retires the old `ManagedMcpClient`, clears cached tool descriptors, and drops that plugin's bypass rules (`RemoveToolBypassApproval`) so stale grants cannot survive a reconfigured server.
- **Result Normalization (`ToolResultCapture` & `ChatHistoryBuilder`)**:
  - Binary images/audio/blobs are stored in `IBlobStorage`. MCP images are uniformly normalized through `ChatImage.Read` (EXIF orientation, `1920px` max edge, PNG/JPEG encoding, `4 MiB` cap) and participate in `offloadedImages` eviction.
  - Follows Codex-style **`structuredContent` fallback**: `structuredContent` is projected as a `ToolContentBlock.Text` only when `content` contains no text blocks (avoiding duplicate JSON tokens when servers follow MCP's backwards-compatible text mirror convention) while still preserving `StructuredContent` and `ProtocolDetails` on `ToolContentResult`.

---

## 3. Tool Output Spilling (`ToolOutputWriter` & `ToolResultCapture`)

To keep large tool results from overflowing the model's context window:
- **Streaming Spill (`ToolOutputWriter`)**: Controlled by `ToolOutputSpillOptions` (default `MaxInlineTokens = 8000` with a 25% hysteresis threshold of `10000` via `GetSpillThresholdTokens()`, or `ToolOutputSpillOptions.Unlimited` opt-out for `read_file` and `manage_background_jobs`). Output stays in memory below the threshold and lazily creates a `.outputs/<id>-<file>` file in the chat working directory (`UserFolderPath/workspaces/...`) when exceeded, returning a `ToolContentBlock.SpillOutput` with bounded `HeadAndTail` or `Tail` previews.
- **Multi-Block Fallback Spill (`ToolResultCapture`)**: For completed multimodal/multi-block results (`CallToolResult`, `IReadOnlyList<AIContent>`, or promoted `structuredContent`) whose total text exceeds the threshold, `ApplyFallbackSpillAsync` distributes the inline token budget via **water-filling**, keeping tiny text blocks inline and spilling larger/excess blocks individually in place while preserving original block order, `ProtocolDetails`, and `Properties`.

---

## 4. Tool Approval Architecture (`Ask`, `Auto`, `FullAccess`)

Everywhere enforces a two-layer consent model (`ChatService.InvokeFunctionAsync` outer gate + tool-internal `RequestConsentAsync` inner gate for resolved file paths, shell commands, and UI action batches).

**Outer gate order** (`ChatService.ProcessConsentAsync`), first match wins:

| # | Check | Result |
| :--- | :--- | :--- |
| 1 | `ApprovalMode == FullAccess` | allow once |
| 2 | Global `ToolBypassApprovalRulesets[key]`, else session grant | allow once |
| 3 | `ChatFunction.PermissionConsentHook` returns non-null | that decision |
| 4 | `ApprovalMode == Auto` | `ToolApprovalReviewer` verdict |
| 5 | otherwise | `Ask` card |

The hook runs **after** the rule lookups, so a hook that unconditionally returns `true` (`ChatPlugin.BypassPermissionConsentHook`, used by `apply_patch` and `execute_visual_actions`) removes the outer gate entirely. Those tools own their consent flow internally; never describe their declared permission as the thing that stops them.

### Approval Modes (`Settings.Plugin.ApprovalMode`)
| Mode | Behavior |
| :--- | :--- |
| **`Ask`** *(Default)* | Prompts the user with an interactive approval card in the chat window (allowing once, session remember, path/rule remember where supported, or clicking the **Approve for me** split button to run a one-shot AI safety review). |
| **`Auto`** | Delegates pending consent to the private **`ToolApprovalReviewer`** assistant (`SystemAssistantSettings.ToolApproval`). The reviewer inspects `ENVIRONMENT`, `EXECUTION_CONSTRAINTS`, `EFFECTIVE_HISTORY`, `PENDING_ACTION`, and `CONSENT_SCOPE` (and may call `read_file` if `AllowApprovalFileReads` is enabled), then calls `submit_approval`. Auto approvals are **allow-once** (never persisted as permanent bypass rules), and denials return a concise explanation to the main assistant without human fallback. |
| **`FullAccess`** | Bypasses both outer and inner approval gates (requires an explicit confirmation acknowledgement stored in `PersistentState.HasAcknowledgedFullAccess`, guarded against stale callbacks on cancellation/detach). Disabled tools, OS privileges, and argument validation remain enforced. |

### Turn Lifetime & Mid-Turn Switching
- A turn captures `ApprovalMode` when `GenerationContext` starts (shared with nested subagents in that turn via `GenerationApprovalState`).
- Changing the global mode while a turn is running shows a banner allowing the user to **Switch now** for the active turn or apply it only to subsequent turns.

---

## 5. Tool Rule Keys & Priority

Rule bookkeeping lives in `Everywhere.Core/Chat/Plugins/ToolRulesets.cs`; per-invocation resolution lives in `Harness/Execution/FunctionCallContext.cs`.

### 5.1 Key format (`ToolSettingsKey`)

| Kind | Format | Example |
| :--- | :--- | :--- |
| Plugin | `p:<pluginKey>` | `p:file_system` |
| Function | `f:<pluginKey>/<functionName>` | `f:file_system/read_file` |
| Function prefix | `f:<pluginKey>/` | `f:file_system/` |
| Concrete operation | `f:<pluginKey>/<functionName>/permission/<id>` | `f:file_system/read_file/permission/<escaped id>` |

Each segment is JSON-Pointer escaped (`~` → `~0`, `/` → `~1`, `:` → `~2`), so plugin and function names can never collide with separator characters. `Unescape` decodes in a single left-to-right pass, so `~01` correctly yields `~1`.

`id` is the tool-chosen discriminator for an inner-gate consent: a resolved absolute path, a shell command, or a UI action batch. That is what makes "remember this path only" possible.

### 5.2 Two independent settings bags (`PluginSettings`)

- `ToolEnablementRulesets` — **enablement**. A missing entry inherits the tool definition's default. Only MCP functions are globally toggleable.
- `ToolBypassApprovalRulesets` — **approval bypass**. `false` means "ask again", **not** "deny".
- `ChatContext.ToolBypassApprovalRulesets` — **session-scoped** grants, consulted before the global bag and never written to `settings.json`.

### 5.3 Priority ladder

`ToolRulesetsPipeline` folds its sources in order; each later source overrides earlier ones wherever it has an opinion (`source.GetRule(...) ?? current`). Bypass then resolves as:

```
function rule  →  plugin rule  →  function.IsDefaultBypassApproval
```

guarded by `function.CanBypassApproval`: a tool declaring `canBypassApproval: false` (e.g. `execute_in_terminal`) can never be granted a persistent bypass rule, whatever the settings bag contains.

### 5.4 Granting a whole plugin

`ToolBypassApprovalPolicy.SetPluginRule` writes `p:<key> = true` **and deletes every `false` function-level exception** under that plugin's prefix, so "allow the whole plugin" stays literal instead of degrading into a mere default. New function-level exceptions may still be recorded afterwards.

### 5.5 Invocation scheduling flags

| Flag | Effect | Declared by |
| :--- | :--- | :--- |
| `SupportsParallelInvoke` | Adjacent opted-in calls inside one model response are grouped and run via `Task.WhenAll` | `manage_background_jobs`, `web_search` |
| `SupportsBackgrounding` | An in-flight foreground call can become a session background job (`TryMoveToBackground`) without being killed by foreground cancellation | `run_subagent`, `execute_in_terminal` |

Calls that do not opt in run strictly in order. A user **Steer** marks every remaining call in the batch as skipped (`MarkRemainingToolsSkippedAsync`) rather than cancelling them silently, and an unknown tool name returns FuzzySharp suggestions (`Process.ExtractTop`, score ≥ 60) instead of a bare "not found".
