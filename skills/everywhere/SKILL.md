---
name: everywhere
description: >-
  Comprehensive knowledge base for Everywhere (Sylinko's context-aware cross-platform desktop AI assistant) and its C#/.NET 11 codebase.
  Use when guiding users on how to operate the Everywhere UI (Tray icon, Floating Chat Window, Main Window pages, buttons, hotkeys, and step-by-step workflows), answering questions about features, settings, text selection toolbar, custom/system assistants, model providers, Prompt Manager, authoring Strategy Engine (.strategy.md) or Skills (SKILL.md) files, built-in tools/MCP, or troubleshooting; OR when developing, debugging, or reviewing the Everywhere source code (Avalonia UI, Visual Context & Automation, Process Isolation, LLM Request runtime, Terminal PTY, Settings Engine, I18N, and IL patching).
license: Apache-2.0
metadata:
  author: Sylinko
  version: "1.0.0"
  repository: "https://github.com/Sylinko/Everywhere"
---

# Everywhere Knowledge Base & Developer Guide

**Everywhere** (`Sylinko/Everywhere`) is a context-aware, cross-platform desktop AI assistant built with **.NET 11** and **Avalonia UI** for Windows (`10.0.19041+`), macOS (`Sonoma 14.0+`), and Linux (X11 & Wayland — GNOME, Plasma, Hyprland). Unlike traditional chat apps, Everywhere perceives live screen context via native UI Automation / Accessibility APIs, offers a floating Text Selection Toolbar, recommends context-driven actions via its **Strategy Engine**, and executes tools in isolated/supervised environments.

---

## How to Load Reference Documents (Progressive Disclosure)

Keep context usage minimal by reading only the reference files relevant to the current task.

### Track A: Product Usage, UI Operation, Configuration & Authoring (For End-Users & In-App Assistant)

1. **[UI Navigation, Window Layout & Step-by-Step Operation Guide](references/ui-navigation-and-operations.md)**
   - **Read first when a user asks how to operate Everywhere or where a feature/button is located in the UI** (e.g., Tray icon actions, Chat Window title bar & hotkeys (`Ctrl+G`, `Ctrl+H`, `Ctrl+N`, `Ctrl+D`, `Ctrl+W`), History Drawer (`Ctrl+Shift+F`), Input Area controls including Queue/Steer, Approve-for-me split button, Tool Approval selector, and Context Usage Ring, Main Window sidebar pages (`Home`, `Custom Assistants`, `Prompt Manager`, `Tools` [`Built-in`, `Permissions & Approval`, `MCP Servers`], `Skills`, 6 `Settings` sub-pages with `Proxy` inside `Common`, and Cloud Sync / Privacy links), plus step-by-step *"How Do I...?"* recipes).
2. **[User Guide, Settings, Shortcuts & Storage Paths](references/user-guide-overview-and-settings.md)**
   - Read when the user asks about system requirements, local file/database/cache paths (`RuntimeConstants`), global keyboard shortcuts (`Ctrl+Shift+E`), Text Selection toolbar & exclusion rules, Chat Window settings, Network Proxy (`ProxyMode`: `None`/`System`/`Custom`), Windows Service Mode (`HostsStatus`), or telemetry & privacy controls.
3. **[Assistants, Model Providers & Prompt Manager](references/assistants-models-and-prompts.md)**
   - Read when configuring Custom Assistants (including custom HTTP request headers and per-assistant tool overrides), polymorphic `HybridAssistant` System Assistants (`TitleGeneration`, `ToolApproval`, `Subagent`, `ImageUnderstanding`) and `TextSelectionSettings.Assistant`, model providers/schemas (`OpenAIResponses`, `OpenAI`, `Anthropic`, `Google`, `GoogleInteractions`, `Mistral`, `Ollama`, Official Cloud), context compression, or managing prompts and `{Placeholders}` in Prompt Manager (`prompt.db`).
4. **[Built-in Plugins, MCP Tools & Tool Approval](references/plugins-mcp-and-tool-approval.md)**
   - Read when the user asks what tools Everywhere has (`essential`, `visual_context`, `file_system`, `terminal`, `web`, `officecli`, Windows `everything`, macOS `system`, Linux `fdfind`), how MCP servers, `HttpHeaderEditor`, and `structuredContent`/image capture work, how long outputs spill to `.outputs/` or move to background execution, or how Tool Approval modes (`Ask`, `Auto`, `FullAccess`) and trusted file-system rules work.
5. **[Authoring Strategies (`.strategy.md`) & Skills (`SKILL.md`)](references/strategies-and-skills-authoring.md)**
   - Read when creating, debugging, or explaining Everywhere **Strategies** (`everywhere.strategy/v1`, `when` Condition DSL, `visual.exists`/`visual.match`, `extra.file_manager.*`, `from` inheritance, `tools` rulesets, `preprocessors`) or managing bundled/local **Skills** (`Assets/Skills`, `~/.everywhere/skills`, `~/.agents/skills`, read via local filesystem paths).

### Track B: Source Code Architecture & Engineering (For Contributors & Coding Agents)

6. **[Architecture, Assemblies & Core Subsystems](references/architecture-and-modules.md)**
   - Read when exploring or modifying the Everywhere repository (`Everywhere.slnx`), understanding assembly boundaries, **Process Isolation** (`Main`, `Input Host`, `Automation Host`, `--hosts-control`, `Watchdog`, RPC), **Visual Context & Automation** (Weighted BFS Snapshot vs. Build pipeline, `CompositeTarget`, Text Selection monitoring), **LLM Harness Runtime** (`ModelSession` / `ModelSessionFactory`, `ChatHistoryBuilder`, `ToolOutputWriter` / `ToolResultCapture`, `ChatBackgroundJobManager`, exception normalization), **Terminal PTY** (`TerminalSession`, `TerminalParser`, OSC 633, `ITerminalOutputSink`), **Settings Engine** (`_jsonObj` patching), or **Dependency Patching** (`3rd/` forks, mirror projects, and `MonoMod` static IL weaving).
7. **[Development Workflow, Build & Coding Conventions](references/development-build-and-conventions.md)**
   - Read before writing C# or AXAML code, running builds/tests, adding localization keys (`IDynamicLocaleKey` / `.I18N()`), or working on Avalonia Views/Presentation objects. Summarizes mandatory repository rules (`AGENTS.md`, `AvaloniaViewPresentation.md`, `.NET 11` & macOS Xcode workload setup).

---

## Quick Orientation Cheat Sheet

### UI Surfaces & Navigation Quick Map
| UI Surface | How to Open | Key Controls & Navigation |
| :--- | :--- | :--- |
| **System Tray / Menu Bar Icon** | Always running in tray/menu bar | **Single-click**: Open Floating Chat Window · **Double-click**: Open Main Window · **Right-click**: Context menu (*Open Chat Window*, *Open Main Window*, *Enable Chat Window Shortcut*, *Exit*). |
| **Floating Chat Window** | `Ctrl+Shift+E` or single-click Tray icon | **Title Bar**: Temporary Chat (`Ghost`, `Ctrl+G`), History Drawer (`History`, `Ctrl+H`, search `Ctrl+Shift+F`), New Chat (`+`, `Ctrl+N`), Pin Window (`Pin`, `Ctrl+D`), Close (`X`, `Ctrl+W`).<br>**Input Area**: Attachment menu (`Paperclip`: Pick Visual Element, Screenshot, Paste, File), Custom Assistant selector (with shortcut to assistant config), Tool Approval selector (`Ask`/`Auto`/`FullAccess`), Approve-for-me action when confirmation is pending, Context Usage Ring (click to **Compact Context**), Send/Queue/Steer/Cancel. |
| **Main Window (Dashboard)** | Double-click Tray icon or right-click → *Open Main Window* | **Left Sidebar**: `Home` → `Custom Assistants` (API keys/models/headers/per-assistant tool overrides) → `Prompt Manager` → `Tools` / `Chat Plugins` (`Built-in`, `Permissions & Approval`, `MCP Servers`) → `Skills` → `Settings` (`Common` [incl. `Proxy`], `Display`, `Shortcut`, `Chat Window`, `System Assistant`, `Text Selection`) → Bottom-left **User Profile / Cloud Sync** button. |
| **Text Selection Toolbar** | Select text in any non-excluded app | Floating quick-action buttons + overflow menu + inline freeform input (configured in **Main Window → Settings → Text Selection**). |

### Key Local Directories (User Machine)
| Path | Purpose |
| :--- | :--- |
| `~/.everywhere/` (`EVERYWHERE_USER_DIR`) | User/agent root (`UserFolderPath`): user skills (`~/.everywhere/skills`), chat working directories, and isolated agent artifacts. |
| `%APPDATA%/Everywhere` *(Win)* / `~/Library/Application Support/Everywhere` *(macOS)* / `~/.config/Everywhere` *(Linux)* (`EVERYWHERE_DATA_DIR`) | Writable data root (`WritableFolderPath`): `settings.json`, `db/chat.db`, `db/prompt.db`, logs, and `bin/`. |
| `<WritableFolderPath>/cache` (`EVERYWHERE_CACHE_DIR`) | Disposable cache root (`CacheFolderPath`): image loader cache, model catalog cache, and temporary files. |
| `%LOCALAPPDATA%/Everywhere/.device_id` *(Win)* / `~/.local/share/Everywhere/.device_id` | Persistent 36-char GUID v7 device identifier. |
| `~/.agents/skills/` | Cross-agent shared skills directory (enabled by default in Everywhere). |

### Core Built-in Plugin Keys & Functions
| Plugin Key | Functions |
| :--- | :--- |
| `essential` | `run_subagent`, `manage_todo`, `ask_user_question`, `view_image`, `manage_background_jobs` |
| `visual_context` | `list_windows`, `capture_visual_element`, `query_visual`, `read_visual_text`, `execute_visual_actions` |
| `file_system` | `search_files`, `search_file_content`, `read_file` (text, PDFs, binary), `apply_patch` |
| `terminal` | `execute_in_terminal` (PTY-backed with OSC 633 shell integration & automatic backgrounding) |
| `web` | `web_search`, `web_extract` |
| `officecli` | `officecli` (single-binary `.docx`/`.xlsx`/`.pptx` tool; read the bundled `OfficeCLI/SKILL.md` path shown in `<skills>` before use) |
| `everything` *(Win)* | `search_files` (ultra-fast NTFS filename search via Everything engine) |
| `fdfind` *(Linux)* | `search_files` (fast filename search via `fd` / `fdfind`) |
| `system` *(macOS)* | `manage_reminders`, `manage_calendar`, `send_email`, `open_maps`, `manage_notes`, `open_url`, `execute_applescript` |

### High-Level Architecture Map
```text
Everywhere.Windows / Everywhere.Mac / Everywhere.Linux (Platform Entry & Native Interop)
  │
  ├──► Everywhere.Core (UI, ChatService, Harness [ModelSession, Context, Tools, Background Jobs], StrategyEngine, Skills, Plugins, SettingsEngine)
  │      ├──► Everywhere.Abstractions (Shared Interfaces, RuntimeConstants, Skill/Strategy Contracts)
  │      ├──► Everywhere.Automation (Platform-neutral VisualElement, VisualContext, Snapshot/Build Pipeline)
  │      ├──► Everywhere.Media (Screen/Audio Capture & Media Utilities)
  │      ├──► Everywhere.Modding.Hosting & Everywhere.Plugin.Hosting (Collectible Mod & Plugin Hosts + SDKs)
  │      ├──► Everywhere.ProcessIsolation (Main <-> Input Host / Automation Host RPC & Resource Handles)
  │      ├──► Everywhere.Prompting (PromptNode, PromptCompactElement, Document Renderers)
  │      ├──► Everywhere.Terminal (PTY Session, VT/CSI/OSC 633 Parser, TerminalRun, ITerminalOutputSink)
  │      └──► Everywhere.Cloud (OAuth, Official Model Gateway, Chat & Resource Sync)
  │
  ├──► Everywhere.Watchdog (Process lifecycle supervision)
  └──► Source Generators & Build Tasks
         ├──► Everywhere.Configuration.SourceGenerator ([GeneratedSettingsItems], JSON Patch Descriptors)
         ├──► Everywhere.I18N.SourceGenerator (Resx -> LocaleKey & IDynamicLocaleKey)
         ├──► Everywhere.ProcessIsolation.SourceGenerator (RPC Proxies & Dispatchers)
         └──► Everywhere.BuildTask.Patcher (Compile-time MonoMod Static IL Weaving for patches/*)
```
