# UI Design & ShadUI Styling Guide

Everywhere renders its UI with **ShadUI** (built on Avalonia `SimpleTheme`), **not** `FluentTheme` or WinUI. Follow the tokens, control classes, and layout rules below so mod pages, sidebar panels, dialogs, and `ChatWindow` contributions feel native across light/dark modes, OS accent colors, and installed theme mods (`everywhere.themes`).

---

## 1. Core Principles

1. **Prefer theme tokens by default**: Avoid hardcoding `#RRGGBB`, `Colors.*`, or `Brushes.*` (except `Transparent`) unless your mod has a clear, intentional visual design or custom palette of its own. Binding via `{DynamicResource ...}` in AXAML or `DynamicResourceExtension` / `GetResourceObservable(...)` in C# keeps UI aligned with light/dark mode, OS accent overrides, and `everywhere.themes` automatically. When intentionally using custom colors, verify readability and contrast across both light and dark modes.
2. **Never use `FluentTheme` resource keys**: Keys like `SystemControlForegroundBaseMediumBrush`, `ThemeAccentBrush`, or `ControlFillColorDefaultBrush` do not exist in ShadUI and silently resolve to `null`/transparent.
3. **Never instantiate `new ShadTheme()`**: `SystemAccentColors` enforces a single process-wide instance and throws `InvalidOperationException` if a second `ShadTheme` is created. Mod controls, views, and host-owned windows already inherit `ShadTheme` from `Application.Current.Styles`.
4. **Prefer `TablerIcon` (`Tabler.Avalonia`) for standard UI icons**: Use `Size="{DynamicResource FontSizeL}"` by default, or `FontSizeM` / `FontSizeS` inside dense chips and toolbars, unless you are intentionally providing custom artwork or brand icons.
5. **Respect localization width**: UI strings vary significantly across `en`, `zh-Hans`, `ja-JP`, and other locales. Prefer `Auto` / `*` sizing, `TextTrimming="CharacterEllipsis"`, and `ToolTip.Tip` instead of rigid pixel widths.

---

## 2. Verified ShadUI & Everywhere Resource Tokens

### Surface & Container Colors

| Token | Intended Use |
| :--- | :--- |
| `WindowBackgroundColor` | Primary window canvas background |
| `SidebarBackgroundColor` | Left/right sidebar background |
| `TitleBarBackgroundColor` | Top title bar surface |
| `CardBackgroundColor` | Standard elevated card / panel background |
| `LightCardBackgroundColor` | Subtle translucent card overlay inside an existing card or sidebar |
| `SecondaryCardBackgroundColor` | Recessed / contrasting secondary surface (e.g., code or nested containers) |
| `PopupBackgroundColor` | Flyouts, dropdowns, and popovers |
| `ToolTipBackgroundColor` | ToolTip surface |
| `DialogBackgroundColor` | Modal dialog surface |
| `InputBackgroundColor` | Input boxes (`TextBox`, `ComboBox`, etc.) |
| `SettingsItemBackgroundColor` | Settings-row surface |
| `SettingsItemHoverBackgroundColor` | Settings-row hover highlight |

### Borders, Selection & Hover Colors

| Token | Intended Use |
| :--- | :--- |
| `BorderColor` | Standard 1 px divider or control outline |
| `BorderColor60` / `BorderColor30` | Softer subtle borders, separators, and pill fills |
| `OutlineColor` | Outlined buttons / focus-adjacent borders |
| `GhostColor` | Neutral subtle fill / active ghost chip |
| `GhostHoverColor` / `GhostHoverColor50` | Hover state for ghost buttons and interactive rows |
| `SelectionColor` / `SelectionHoverColor` | Selected item / highlight tint |
| `SelectedTabBackgroundColor` | Active segmented tab indicator background |

### Text & Semantic Colors

- **Neutral text**: `ForegroundColor` (primary), `ForegroundLeadColor` (lead/subdued heading), `MutedColor` (secondary/caption text).
- **Accent (dynamic OS or theme override)**: `PrimaryColor`, `PrimaryColor75`, `PrimaryColor50`, `PrimaryColor25`, `PrimaryColor10`, `PrimaryForegroundColor`, `PrimaryHoverColor`.
- **Secondary / Destructive**: `SecondaryColor` (`75`, `50`, `10`, `SecondaryForegroundColor`), `DestructiveColor` (`75`, `50`, `10`, `DestructiveForegroundColor`).
- **Status colors**: `InfoColor`, `SuccessColor`, `WarningColor`, `ErrorColor` — each provides `60`, `20`, `10`, and `5` opacity variants (e.g., `WarningColor20`, `ErrorColor60`).

### Typography & `TextBlock` Classes

- **Font sizes**: `FontSizeXs` (`10`), `FontSizeS` (`12.8`), `FontSizeM` (`14`), `FontSizeL` (`16`), `FontSizeXl` (`20`), `FontSize2Xl` (`24`), `FontSize3Xl` (`30`), `FontSize4Xl` (`48`).
- **Monospace font**: `MonospaceFontFamily` (defined in `Everywhere.Core` `Assets/Resources.axaml`).
- **`TextBlock` classes**: `h1`, `h2`, `h3`, `h4`, `p`, `Lead`, `Large`, `Caption` (`FontSizeS`), `Small` (`FontSizeXs`), `Muted` (`MutedColor`), `Error` (`DestructiveColor`).

### Corner Radii & Shadows

- **Radii**: `SmCornerRadius` (`4`), `MdCornerRadius` (`6`), `LgCornerRadius` (`8`), `XlCornerRadius` (`12`), `2XlCornerRadius` (`16`), `3XlCornerRadius` (`24`), `4XlCornerRadius` (`32`), `FullCornerRadius` (`999`).
- **Elevation**: `Shadow`, `CardShadow`, `PopupShadow`, `PopupBorderThickness`.
- **Utility classes** (on `Button` and `Badge`): `rounded-none`, `rounded-xs`, `rounded-sm`, `rounded-md`, `rounded-lg`, `rounded-xl`, `rounded-2xl`, `rounded-3xl`, `rounded-4xl`, `rounded-full`.

---

## 3. Verified ShadUI Controls, Style Classes & Attached Helpers

Add the ShadUI namespace in AXAML:

```xml
xmlns:shadui="clr-namespace:ShadUI;assembly=ShadUI"
```

| Control | Verified Classes | Common Attached Helpers / Notes |
| :--- | :--- | :--- |
| `Button` | Variants: `Primary`, `Secondary`, `Outline`, `Ghost`, `Destructive`, `Muted`<br/>Shape/size: `Compact`, `Minimal`, `NoPadding`, `Icon`, `DestructiveIcon`, `LargeIcon`, `Rounded`, `SettingsItem` | `shadui:ButtonAssist.Icon`, `ShowProgress`, `HoverBackground`, `HoverForeground`, `PressedBackground` |
| `ToggleButton` | `Primary`, `Secondary`, `Outline`, `Ghost`, `Compact`, `Minimal`, `LargeIcon`, `NoPadding` | `shadui:ButtonAssist.CheckedBackground`, `CheckedForeground`, `HoverBackground` |
| `Badge` | *(default Primary)*, `Secondary`, `Destructive`, `Outline` | Combine with `rounded-full` or `rounded-md` as needed |
| `TextBox` | `Compact`, `Clearable`, `PasswordReveal`, `ClearablePassword` | `shadui:ControlAssist.Label`, `Hint`, `Height`; `shadui:TextBoxAssist.FormatNumber`; or `Theme="{StaticResource InlineFieldTextBoxTheme}"` for underlined inline fields |
| `Expander` | `Ghost`, `NoIcon`, `ReverseIcon` | `shadui:ExpanderAssist.HeaderBackground`, `HeaderHoverBackground` |
| `shadui:Card` | — | `Header`, `Footer`, `HasShadow`, `shadui:CardTitle`, `shadui:CardDescription` |
| `Layout / Feedback` | — | `shadui:NavigationView`, `shadui:SmoothBorder`, `shadui:Skeleton`, `shadui:BusyArea`, `shadui:Loading`, `ToggleSwitch`, `ComboBox`, `ListBox`, `DialogManager`, `ToastManager` |

---

## 4. Layout & Density Recipes

### Native AXAML Mod Page / Sidebar Panel

```xml
<UserControl
  x:Class="Alice.MyMod.MyModView"
  xmlns="https://github.com/avaloniaui"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  xmlns:shadui="clr-namespace:ShadUI;assembly=ShadUI">
  <ScrollViewer>
    <StackPanel MaxWidth="760" Margin="24" Spacing="16">
      <StackPanel Spacing="4">
        <TextBlock Classes="h1" Text="{Binding TitleKey^}"/>
        <TextBlock Classes="Muted Caption" Text="{Binding SubtitleKey^}" TextWrapping="Wrap"/>
      </StackPanel>

      <shadui:Card Padding="20">
        <shadui:Card.Header>
          <DockPanel LastChildFill="True">
            <Button
              Classes="Ghost Icon"
              DockPanel.Dock="Right"
              ToolTip.Tip="{Binding RefreshTipKey^}"
              Command="{Binding RefreshCommand}">
              <TablerIcon Kind="Refresh" Size="{DynamicResource FontSizeM}"/>
            </Button>
            <StackPanel Spacing="2">
              <shadui:CardTitle>Connection</shadui:CardTitle>
              <shadui:CardDescription>Configure endpoint and sync options.</shadui:CardDescription>
            </StackPanel>
          </DockPanel>
        </shadui:Card.Header>

        <StackPanel Spacing="12">
          <TextBox
            Classes="Clearable"
            shadui:ControlAssist.Label="Endpoint"
            PlaceholderText="https://example.com"/>
          <shadui:Badge Classes="Secondary rounded-full" HorizontalAlignment="Left" Content="Ready"/>
        </StackPanel>

        <shadui:Card.Footer>
          <StackPanel Orientation="Horizontal" HorizontalAlignment="Right" Spacing="8">
            <Button Classes="Outline" Content="Reset"/>
            <Button Classes="Primary" Content="Save"/>
          </StackPanel>
        </shadui:Card.Footer>
      </shadui:Card>
    </StackPanel>
  </ScrollViewer>
</UserControl>
```

### Pure-C# Dynamic Theme Binding (`CreateContent` / `everywhere.api` Factories)

When building controls in C# (for example inside `ModAttachmentHandler<TPayload>.CreateContent` or `IChatRightSidebar` factories), bind resources dynamically rather than reading a brush once at construction time:

```csharp
using Avalonia;
using Avalonia.Controls;
using Avalonia.Layout;
using Avalonia.Markup.Xaml.MarkupExtensions;
using Tabler.Avalonia;

var chip = new StackPanel
{
    Orientation = Orientation.Horizontal,
    Spacing = 4,
    VerticalAlignment = VerticalAlignment.Center
};

var icon = new TablerIcon
{
    Kind = TablerIconKind.Sparkles,
    Size = 12.8
};
icon[!TablerIcon.ForegroundProperty] = new DynamicResourceExtension("PrimaryColor");

var label = new TextBlock
{
    Text = "DeepWiki",
    VerticalAlignment = VerticalAlignment.Center,
    TextTrimming = Avalonia.Media.TextTrimming.CharacterEllipsis
};
label[!TextBlock.FontSizeProperty] = new DynamicResourceExtension("FontSizeS");
label[!TextBlock.ForegroundProperty] = new DynamicResourceExtension("ForegroundColor");

chip.Children.Add(icon);
chip.Children.Add(label);
```

> If your custom control subscribes to observables/events or owns `Bitmap` / native resources, implement `IDisposable` so host containers (`ModAttachmentContentHost`, sidebar tabs, etc.) detach and dispose it cleanly on hot unload.

### `ChatWindow` Density & Safety Rules

- Keep toolbar actions, chips, and composer controls compact (`FontSizeS`, `Ghost Compact` or `Ghost Icon`, `TextTrimming="CharacterEllipsis"`).
- Always attach `ToolTip.Tip` to icon-only buttons so keyboard and mouse users can discover their purpose.
- Wrap tall or variable-length content in a `ScrollViewer` with a sensible `MaxHeight` so floating cards, banners, or overlays never push `ChatInputArea` off-screen or clip at narrow window widths.
- Avoid putting raw `StackPanel` containers around scrollable variable-height lists without constraining height.

---

## 5. Common Visual Pitfalls Checklist

- [ ] **Prefer `{DynamicResource ...}` for colors** unless custom colors are an intentional design choice verified for contrast in both light and dark themes.
- [ ] **No `FluentTheme` keys** (`SystemControl*`, `ThemeAccent*`, `ControlFillColor*`).
- [ ] **No `new ShadTheme()`** in mod code (would crash `SystemAccentColors` singleton).
- [ ] **No fixed narrow widths** that truncate localized strings (`en`, `zh-Hans`, `ja-JP`).
- [ ] **Consistent radii & icons**: prefer `{DynamicResource MdCornerRadius}` / `LgCornerRadius` / `XlCornerRadius` / `FullCornerRadius` and `TablerIcon` unless intentionally customized.
- [ ] **Icon-only buttons have `ToolTip.Tip`**, and constrained text uses `TextTrimming="CharacterEllipsis"`.
