# Everywhere Built-in Plugins, MCP Tools & Tool Approval

## 1. Built-in Chat Plugins & Functions

Everywhere organizes tools into `BuiltInChatPlugin` modules. In Strategy files (`.strategy.md`) and `PluginSettings`, plugins are addressed by their plugin key (e.g., `builtin.file_system` or `file_system`). Built-in plugins do not have global on/off switches; all built-in plugins remain registered and can be disabled or customized per assistant under **Custom Assistants → Tool Settings** (`ToolEnablementRulesets`).

### 1.1 `essential` (Essential Plugin)
Core agent orchestration, image inspection, and session job tools:
- **`run_subagent`**: Launches an isolated, stateless nested agent (`chatContext.CreateNested(title)`) that has access to the same tools except `run_subagent`, `ask_user_question`, and `manage_background_jobs`.
  - Parameters: `prompt` (detailed instructions), `title` (concise task title), `specialization` (`"default"` or `"image-understanding"`).
- **`manage_todo`**: Manages a structured task list in the chat UI (`Reset`, `Update`, `Read`, `Clear`).
- **`ask_user_question`**: Presents an interactive question card in the chat UI and waits for the user's answer.
- **`view_image`** (`FileRead`): Dynamically resolves via `GetAvailableFunctionsAsync` based on the active model's `InputModalities`: for multimodal models it injects normalized `ChatImage` frames directly into context; for text-only models it delegates analysis to the `ImageUnderstanding` system assistant.
- **`manage_background_jobs`**: Inspects (`list`), reads live output from (`output`), or cancels (`stop`) detached background jobs (`bg-N`) started during the session. Finished background jobs notify the chat automatically via `<background-job>` wake messages.

### 1.2 `visual_context` (Visual Context Plugin)
Inspects, captures, queries, and acts on the live desktop accessibility / UI Automation graph:
- **`list_windows`** (`ScreenRead`): Lists current top-level windows and returns integer visual element IDs for subsequent calls.
- **`capture_visual_element`** (`ScreenRead`): Captures a bitmap screenshot of a specific visual element by ID.
- **`query_visual`** *(Experimental, `ScreenRead`)*: Traverses or queries the live visual graph around target elements using Everywhere's bounded Weighted BFS Snapshot & Build pipeline.
- **`read_visual_text`** *(Experimental, `ScreenRead`)*: Paged UTF-16 text reading from a visual element (supports positive and negative offsets).
- **`execute_visual_actions`** *(Experimental, `ScreenAccess`)*: Executes UI Automation actions (click, invoke, focus, set value, key press, selection) on retained visual element targets, gated by internal consent.

### 1.3 `file_system` (File System Plugin)
Unified local file operations delegated through `FileHandlerContextFactory` (`LocalFileHandler`, `TextFileHandler`, `BinaryFileHandler`, `PdfFileHandler`):
- **`search_files`** (`FileRead`): Regex search for file/directory names under `path` (`filePattern`, `skip`, `maxCount`; 20s timeout; ignores common build/hidden folders).
- **`search_file_content`** (`FileRead`): Regex content search across text files.
- **`read_file`** (`FileRead`): Reads lines from text files, extracts text from PDFs (`PdfPig`), or reads formatted binary hex dumps.
- **`apply_patch`** (`FileAccess`): Applies multi-file unified/hunk patches (`PatchParser`, `PatchHunkMatcher`, `PatchReviewSession`, `PatchCommitter`). Gathers user/auto approval decisions across affected files before committing.
- **Trusted Path Whitelist (`FileSystemSettings`)**: Users configure ordered glob/path rules (drag-to-reorder priority in **Tools → Permissions & Approval**) to pre-allow or restrict file operations.

### 1.4 `terminal` (Terminal Plugin)
Cross-platform PTY-backed shell execution (`Porta.Pty`):
- **`execute_in_terminal`** (`ShellExecute`, `canBypassApproval: false` for static bypass rules):
  - Detects the configured shell (`pwsh`, `Windows PowerShell`, `zsh`, `bash`, `sh`).
  - Uses **Rich Strategy (OSC 633 shell integration)** when available to track command boundaries (`A`/`B`/`C`/`D;exitCode`) and falls back to **None Strategy** otherwise.
  - Streams evicted scrollback lines and completion tail lines through `ITerminalOutputSink` directly into `ToolOutputWriter` (spilling long runs to `.outputs/`). Commands exceeding the foreground budget automatically detach into `ChatBackgroundJobManager` and resume via `<background-job>` wake notifications.
  - Note for PowerShell: Chain single-line commands with `;` rather than `&&` when Windows PowerShell 5.1 compatibility is required.

### 1.5 `web` (Web Plugin)
Public internet search and webpage extraction:
- **`web_search`** (`NetworkAccess`): Queries the configured `WebSearchEngineProviderId` (*Official*, *AnySearch*, *Bocha*, *Brave*, *Google*, *Jina*, *Keenable*, *SearXNG*, *Serply*, *Tavily*, *UniFuncs*). Configure the provider under **Tools → Built-in → Web**.
- **`web_extract`** (`NetworkAccess`): Loads and extracts clean Markdown/readable text from a URL via `IWebBrowserHost` / AngleSharp / ReverseMarkdown (spilled as `.md` when oversized).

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
- **Lifecycle & Per-Tool Policies**: Managed by `ManagedMcpClient` and exposed as `ManagedMcpClientTool` instances inside `ChatPluginManager`. In **Tools → MCP Servers**, each MCP tool uses an inline policy selector (`Disabled`, `Require Approval`, `Bypass Approval`, or `Disabled` / `Enabled`).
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

### Approval Modes (`Settings.Plugin.ApprovalMode`)
| Mode | Behavior |
| :--- | :--- |
| **`Ask`** *(Default)* | Prompts the user with an interactive approval card in the chat window (allowing once, session remember, path/rule remember where supported, or clicking the **Approve for me** split button to run a one-shot AI safety review). |
| **`Auto`** | Delegates pending consent to the private **`ToolApprovalReviewer`** assistant (`SystemAssistantSettings.ToolApproval`). The reviewer inspects `ENVIRONMENT`, `EXECUTION_CONSTRAINTS`, `EFFECTIVE_HISTORY`, `PENDING_ACTION`, and `CONSENT_SCOPE` (and may call `read_file` if `AllowApprovalFileReads` is enabled), then calls `submit_approval`. Auto approvals are **allow-once** (never persisted as permanent bypass rules), and denials return a concise explanation to the main assistant without human fallback. |
| **`FullAccess`** | Bypasses both outer and inner approval gates (requires an explicit confirmation acknowledgement stored in `PersistentState.HasAcknowledgedFullAccess`, guarded against stale callbacks on cancellation/detach). Disabled tools, OS privileges, and argument validation remain enforced. |

### Turn Lifetime & Mid-Turn Switching
- A turn captures `ApprovalMode` when `GenerationContext` starts (shared with nested subagents in that turn via `GenerationApprovalState`).
- Changing the global mode while a turn is running shows a banner allowing the user to **Switch now** for the active turn or apply it only to subsequent turns.
