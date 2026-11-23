# Terminal Runtime

zter opens one GTK application window with one terminal tab. Every tab has an
independent VTE terminal and child shell. VTE starts each shell selected by the
user settings and environment with the UTF-8 entries from the parent process
environment and the directory from which zter was launched. A shell exit closes
only its tab; the window closes after the last tab exits.

Starting `zter` without an option presents the existing terminal window of the
profile-matched application without adding a window or tab. When that application
is absent, it opens one window with one tab. `zter --new-tab` adds one tab to that
application, or opens its first window with one tab when absent. If tab detaching
has created multiple windows in the primary process, activation targets its active
terminal window, falling back to its first surviving terminal window. A settings
window is never a tab target.

`zter -s` and `zter --standalone` start a separate application instance
and window in the new process, ignoring any existing instance. A settings reload
targets the normal profile-matched application rather than standalone instances.
Normal and `--new-tab` requests likewise target only that primary application,
even when standalone windows are open. `--new-tab` and `--standalone` cannot be
combined. New tabs inherit the active tab's working directory as described below.
`--run <command>` adds a command to any of these launches, for example
`zter --new-tab --run codex` or `zter -s --run "npm run dev"`. zter types the
command into the shell of a new tab, followed by Enter, once that shell starts,
so the shell's startup files and `PATH` apply and the shell stays open after the
command exits. Without `--new-tab`, a running primary application also gets a new
tab; the command is never typed into an existing tab. The command must be one
line without control characters, and `--run` can appear only once.
`zter -v` and `zter --version` print `zter` followed by the version compiled
from the Cargo package metadata, then exit without loading settings or starting
GTK.

## Tabs

In full mode, tabs share one titlebar row with the window controls. The pinned
symbolic `+` button beside the tab strip and the configured `new_tab` binding
open a new tab, and the close button closes the current tab. The configured
`previous_tab` and `next_tab` bindings select adjacent tabs. Their defaults are `Ctrl+T`,
`Ctrl+PageUp` or `Super+H`, and `Ctrl+PageDown` or `Super+L`.
`zter header mini` keeps the same terminal area as hidden mode. An invisible
`10px` target at the top edge moves the window and accepts dropped tabs. Hovering
over it overlays a full-width bar that uses the full header's background,
settings button, and GTK window controls at about 70% of the full header's size:
a `25px` bar with `20px` buttons, `11px` icons, and `17px` window-control
circles, inset `8px` from the right edge. The bar also moves the window. It
covers the top of the terminal while shown and hides `400ms` after the pointer
leaves both the target and the bar. The terminal grid does not resize. The tab
row remains hidden in mini mode.
`zter header hide` removes both the drag target and icons; `zter header full` or
`zter header show` restores the persistent full row. These commands change all
windows of the running profile-matched application and save the mode for later
windows. Standalone instances adopt it on their next start. Tabs can be
reordered within a window or moved between zter windows in
the same process by dragging them. Dropping on the left or right half of an
existing tab inserts before or after it. Dropping on the blank titlebar drag
area appends the tab. Both valid destinations show a `1px` inset white outline
only while the dragged tab is over them. A hovered tab also shows a white
insertion marker at `25%` or `75%` of its width as the pointer crosses between
its halves, keeping the marker separate from the outline. No placeholder tab is
inserted, and the source tab remains in its existing position until the drop
succeeds. Releasing outside every same-process zter window creates a new window
containing the moved tab without additional app-owned drag UI. A zter window in
another process is not a valid destination; releasing over it instead creates
the new window in the source process. Escape cancels the drag. The internal tab
payload is not exposed as text or file data to other applications. A move
preserves the existing VTE, shell process, title, and runtime zoom; an emptied
source window closes only after the transfer succeeds.
New tabs use the working directory reported by the active tab's shell.
If that directory is unavailable or cannot be represented as UTF-8, they use
the working directory captured when the zter window started. This behavior is
the same in normal and standalone windows.

Closing an idle tab removes it immediately, including when it is the last tab.
If that tab has a foreground process other than its shell, zter instead shows a
modal with `A process is still running. Close this tab?` and the actions Cancel
and Close. Closing the window checks every tab and uses the message `Processes
are still running. Close zter?` when any foreground process is active. Cancel is
the default action, Escape cancels, and only Close confirms. The modal uses a
uniform `12px` corner radius, while Close uses a restrained red accent. A child
shell exit still removes its tab immediately without showing the modal.

Secondary-clicking a tab opens the same compact theme-colored popover used by
the terminal Copy and Paste menu, with `Close to left` and `Close to right`. An
action is disabled when its side is empty, and the anchor tab is never included.
One idle target closes immediately. One target with a foreground process uses
the existing tab-close confirmation; closing multiple targets always uses one
directional confirmation modal and then closes the targets together without
per-tab prompts.

Each tab has the same height as the titlebar. Tab titles are ellipsized at the
available width. Tabs share the available strip width evenly and shrink to a
minimum width of `80px`, retaining the close button and ellipsizing the title in
the remaining space. The new-tab button follows the last tab while the tabs fit.
The expanding drag area after that button retains a minimum width of `40px`.
Only after every tab reaches its minimum width does the strip scroll
horizontally with a mouse wheel or trackpad and automatically reveal the
selected tab. Neutral previous and next controls overlay the strip edges only
when more tabs are hidden in their respective directions. The new-tab button, a
following minimum `40px` drag area, and system window controls remain fixed. The
titlebar content is `36px` high. Its blank area moves the window and
double-clicking that area toggles maximization through GTK's window handle.

A tab initially uses a title such as `bash in zter`, derived from the configured
shell executable. VTE window-title updates from the running shell or terminal
program replace that title. Control characters are converted to spaces before
a title is shown, and the application window follows the active tab's title.
Double-clicking a tab title opens an inline editor. Enter or moving focus
elsewhere saves the title, Escape cancels the edit, and saving an empty title
returns the tab to automatic VTE title updates. A manual title lasts only until
that tab closes and is not overwritten by later VTE title changes. While a
manual title is set, zter still preserves a recognized status at the start of
the latest automatic title: the Codex Braille frames `⠋`, `⠙`, `⠹`, `⠸`, `⠼`,
`⠴`, `⠦`, `⠧`, `⠇`, and `⠏`; the single-glyph statuses `◐`, `◑`, `✦`, `✋`,
`✳`, and `◇`; or the exact segment `[ ! ] Action Required`. A glyph is
recognized only at the start and before whitespace or the end of the title.
The action-required segment must end the title or be followed by its `|`
separator. Unknown, malformed, empty, or removed statuses leave the manual
title unchanged. The editor excludes a recognized status, and the combined
display keeps the existing tab width and end ellipsis.

## Shell Selection

The `shell` setting selects the executable when it is a non-empty string. A
`null` or empty value uses `$SHELL`; a missing or empty environment value falls
back to `/bin/sh`. A non-UTF-8 `$SHELL` value stops startup with an error. A
shell spawn failure is written to standard error and displayed inside the
terminal surface.

## Terminal Surface

The terminal uses the configured font family, font size, scrollback line count,
and theme. The configured `zoom_in` and `zoom_out` bindings and fixed
Control-modified mouse or touchpad scrolling immediately change the active tab's
font size in quarter-point steps between `1` and `6` points and one-point steps
between `6` and `72` points. Zoom stops at `6` when crossing between the two
ranges. The default shortcuts are `Ctrl+=` and `Ctrl+-`. The `zoom_reset`
action resets the active tab to its configured font size when bound. By default
it has no binding.
Runtime zoom does not resize the active tab's PTY grid. It lasts until the
configured `zoom_reset` binding, a settings save, or that tab closes; it does
not change other tabs or the settings file, and new tabs start at 100%.
Ordinary scrolling retains its terminal history behavior. Prompt redraws
produced by the running shell remain outside zter's control. The terminal
scrolls to input on a keystroke, hides the pointer while typing, and recognizes
OSC 8 hyperlinks. Control-primary-clicking a recognized hyperlink opens its URI
with the system-default handler. Other primary clicks retain their terminal
behavior.
`Super+-`, `Super+=`, `Super+,`, `Super+.`, `Super+J`, and `Super+K` use the
corresponding physical key positions and are forwarded to the terminal child as
CSI-u extended keys. The positions resolve from both US and Thai Kedmanee
symbols (`J` and `K` are the Kedmanee `่` and `า` keys), so they keep working
when either keyboard layout is active and applications can distinguish them
from their unmodified characters. Other Super-modified keys retain VTE's native
behavior.

`Ctrl+0` on the physical top-row zero key is forwarded as CSI-u `ESC [ 48 ; 5 u`,
so terminal applications such as Neovim can distinguish it from plain `0`.
The position resolves from US `0` and Thai Kedmanee `จ`; Shift, Alt, and Super
combinations and keypad zero retain their native behavior. Configured zter
shortcuts run first, so a matching application binding (such as `zoom_reset`)
consumes the key instead of forwarding it.

Saving the settings window applies font, theme, padding, and scrollback changes
to every current tab. The configured font size replaces each tab's runtime zoom,
so all current tabs reset to 100% and have the same font size immediately after
the save. Tabs can be zoomed independently again afterward. Background image
and opacity changes apply across current windows, while a shell change affects
only subsequently opened tabs.
The configured Copy binding copies selected text and defaults to `Ctrl+C` on
the physical `C` key across keyboard layouts. Without a selection, `Ctrl+C`
retains the terminal interrupt behavior when
only the shell owns the terminal. When a foreground process owns the terminal,
zter instead shows a modal with `A process is still running. Close?` and the
actions Cancel and Close. Cancel is the default action, Escape cancels, and only
Close sends the interrupt to the terminal child.
The configured Paste binding defaults to `Ctrl+V` on the physical `V` key and
pastes clipboard text across keyboard layouts. When the clipboard offers no
text, zter passes the key to the terminal child so its application can handle
non-text content such as images.
Secondary-click opens a compact theme-colored menu with Copy and Paste actions
and right-aligned shortcut hints; Copy is disabled when there is no selection.
`Ctrl+D` retains its normal shell behavior when no other foreground process is
running. While a foreground process owns the terminal, zter instead shows the
same confirmation modal as `Ctrl+C`. Only Close sends end-of-input to the
terminal child. Modified forms such as `Ctrl+Shift+D` continue to reach it.
`Ctrl+Z` and `Ctrl+Shift+Z` retain their normal terminal behavior when only the
shell owns the terminal. While a foreground process owns the terminal, plain
`Ctrl+Z` shows the same confirmation modal and only Close sends the suspend
character. `Ctrl+Shift+Z` remains suppressed without a modal. Forms with other
modifiers continue to reach the terminal child. Confirmation rechecks that the
foreground process is still active before sending either character.
Each tab shows a vertical overlay scrollbar when its retained history exceeds
the visible page. The scrollbar uses that tab's VTE scroll adjustment and does
not participate in viewport measurement, so appearing or disappearing does not
change the terminal grid or reflow text.
Selected cells swap their existing foreground and background colors, so the
highlight adapts to colored terminal output instead of using one fixed color.
The composition layer paints the configured theme background and optional
background image while VTE remains transparent. `window_opacity` applies only
to this lower composition layer, so terminal text, the cursor, selection, tabs,
the titlebar, and modals remain opaque.

Each tab waits for its first positive viewport allocation, applies that terminal
grid, and only then starts its shell. During continuous window resizing, the
background image follows the window while the terminal grid remains at its last
applied size. After the window allocation is stable for `120ms`, zter applies
its latest grid.

App-owned surfaces do not use shadows. The terminal window has no outer border
and square corners. The terminal content surface uses a
theme-colored top border as the only header/content divider. In mini and hidden
header modes that border stays `1px` but turns transparent, so no line shows and
the terminal grid does not shift. The surface's top, right, bottom, and left
inner padding are independently configurable from `0px` through `128px` and
default to `16px`. The GTK titlebar's theme border is disabled so it
does not create a second dark line. The background image does not add borders or
shrink with terminal padding. Window-manager or compositor decoration remains
system-owned and may include an outer window shadow beyond the window edge.

The unified header, inactive tabs, hover fills, active tabs, borders, drop
targets, menus, settings controls, and dialogs derive their colors from the
configured theme's semantic roles. Outside valid drag-destination feedback,
tabs have no app-owned border, outline, or shadow. Header hover transitions
last `180ms`. Every tab-close button is a circular `20px` control and uses the
theme's stronger hover role. The destination outline does not alter tab or
titlebar allocation, and the source tab does not highlight itself. Native
window controls use compact spacing and do not receive an additional app-owned
hover fill. The new-tab button and the first native window control retain a
minimum `40px` draggable gap while tabs overflow.

## Theme Palette

Theme colors are assigned to semantic roles before they are used by terminal
and GTK styling. Every theme uses a zter-oriented dark terminal background with
theme-specific accent, foreground, muted foreground, border, hover, cursor,
selection, and ANSI roles. Red is reserved for error affordances and for the
normal and bright ANSI red slots used by terminal programs for error semantics.

| Role       | Normal             | Bright             |
| ---------- | ------------------ | ------------------ |
| Black      | Theme background   | Muted foreground   |
| Red        | `#E06C75`          | `#E06C75`          |
| Green      | `#8FC07A`          | `#9DC980`          |
| Yellow     | `#D7B469`          | `#E4C078`          |
| Blue       | Theme accent       | Theme accent       |
| Magenta    | `#C586C0`          | `#D099CB`          |
| Cyan       | `#6FC8D8`          | `#7FD7E5`          |
| White      | Theme foreground   | `#FFFFFF`          |

The supported theme keys are `purple`, `white-mist`, `white-sky`,
`forest-calm`, `one-half-gray`, `red`, and `mauve`. The default is
`one-half-gray`, and the removed `one-half-dark` key loads as `one-half-gray`.

## Background Image

The `background_image` setting defaults to `"builtin"`, which selects the
default zter image embedded in every debug and release binary. Another
non-empty string selects an image path, while `null` or an empty string disables
the image layer. `ZTER_BACKGROUND_IMAGE` overrides that value for one process,
and an empty override disables the image layer. `ZTER_WALLPAPER` remains a
compatibility alias when `ZTER_BACKGROUND_IMAGE` is not set. A missing or
unreadable external image falls back to the default image; if the default image
cannot load, zter keeps the prepared theme background.

Before presenting the window, zter decodes the selected image, reduces images
larger than the pixels needed to cover the connected display, and applies the
theme background, Screen blend mode, `background_image_opacity`, and
`window_opacity`. When the image layer is disabled, zter prepares a solid
theme background texture instead of doing image work. The result is one texture
shared by every tab. GTK scales that unchanged texture to cover each terminal
surface while preserving its aspect ratio; interactive terminal redraws do not
decode, resize, or blend the background image again. Both VTE background
painting and the terminal widget's GTK CSS background remain transparent.

`zter settings reload` rereads background image and opacity settings in the
running profile-matched application. Background preparation runs on a temporary
worker thread, and the completed texture replaces the shared texture for all
tabs on the GTK main thread. Reloading does not restart terminal children; a
failure keeps the active texture.

Settings paths, defaults, ranges, and failure handling are documented in
[Settings](settings.md).
