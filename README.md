<p align="center"><img src="data/icons/vaela.svg" width="128" alt="The Vaela logo: the stars of the Sail constellation forming a V, the lowest one coral"></p>

# Vaela

A Wayland desktop that works like the Vivaldi browser: mouse gestures, a radial
menu on a right-click hold, workspaces as vertical tabs, and per-workspace window
layouts that float, tile or scroll. Vaela runs on KDE's KWin and reuses Plasma's
panels, services and settings, and appears as its own **Vaela** session on the
login screen.

<p align="center">
  <img src="docs/screenshots/radial-menu.png" width="360" alt="The radial menu with the Terminal item hovered">
  <img src="docs/screenshots/workspace-bar.png" width="230" alt="The workspace bar with three workspaces">
</p>
<p align="center">
  <img src="docs/screenshots/settings.png" width="440" alt="Vaela Settings">
  <img src="docs/screenshots/quick-commands.png" width="390" alt="Quick Commands">
</p>

## Features

- **Three window layouts per workspace.** *Float* leaves windows where you put
  them, *Auto Tiling* arranges them in a grid, and *Scrollable* puts them in a
  horizontal strip of full-height columns with the focused one in the middle of
  the screen. Each workspace in each activity remembers its own layout.
- **Radial menu.** Hold the right mouse button (half a second by default), move onto
  an item and let go. Applications, shell commands and desktop actions, with your own
  images.
- **Mouse gestures.** Draw with the right button to switch workspaces, close or
  maximize windows, open Quick Commands and more. Every stroke can be rebound.
- **Workspace bar.** Push the pointer against the right edge for your workspaces
  as tabs, with each one's layout and window count.
- **Layout switch.** Move the pointer to the top edge, just left of the top-right
  corner, to change the current workspace's layout.
- **Quick Commands** (F2) and **Vaela Settings** (Meta+Ctrl+S), with direct links
  to Plasma's pages for displays and HDR, sound, printers, power, keyboard,
  mouse, shortcuts and system information.
- **Multiple monitors.** Run Vaela on the primary monitor, on all of them, or on
  the ones you pick; the others behave like plain Plasma.
- **Your own shortcuts.** Every Vaela key can be changed in Settings.
- **Workspace backgrounds.** Give each workspace its own video or picture, with
  sound, scaling, speed, dim and blur options.

## Requirements

- Arch Linux or CachyOS, or Fedora 44/45 and their Atomic derivatives, x86_64.
- A matching KWin build. Vaela uses KWin's internal interfaces and must be rebuilt
  after KWin updates. The Arch package pins the upstream KWin version it builds
  against. Arch support is built for Plasma/KWin 6.8.4 and Qt 6.12.1.

## Installing

**Arch Linux / CachyOS**

Download the `.pkg.tar.zst` from the [releases page](https://github.com/PreCosmos/Vaela/releases), then install it:

```bash
sudo pacman -U ./vaela-desktop-1.3.10-1-x86_64.pkg.tar.zst
```

Log out and select **Vaela** at the login screen. Remove it with
`sudo pacman -R vaela-desktop`. Rebuild using the instructions below if your
KWin version differs from the release package.

**Fedora**

Build the RPM (see [Building](#building)) or download one from the [releases page](https://github.com/PreCosmos/Vaela/releases).
Pick the file for your Fedora release: `fc45` for Fedora 45, `fc44` for Fedora 44.
`rpm -E %fedora` prints your release. The commands below use the Fedora 45 file.

**Fedora Atomic (Bazzite, Kinoite, Silverblue)**

```bash
rpm-ostree install ./vaela-desktop-1.3.2-1.fc45.x86_64.rpm
```

Replacing an earlier local build (including the old `vela-desktop` package):

```bash
rpm-ostree install --uninstall vela-desktop ./vaela-desktop-1.3.2-1.fc45.x86_64.rpm
```

**Fedora Workstation**

```bash
sudo dnf install ./vaela-desktop-1.3.2-1.fc45.x86_64.rpm
```

Make sure your system is up to date first (`rpm-ostree upgrade` or `sudo dnf upgrade`), and use a Vaela RPM built against its installed KWin version.

Reboot (Atomic) or log out (Workstation), then choose **Vaela** in the session
menu of the login screen. Installing pulls in KWin and the parts of Plasma that
Vaela uses; GNOME or Plasma sessions you already have stay available.

To remove it: `rpm-ostree uninstall vaela-desktop`, or `sudo dnf remove vaela-desktop`.

## Using Vaela

### Layouts

Move the pointer to the **top edge** of the screen, a little to the left of the
top-right corner (which stays free for a maximized window's close button). A short
coral handle there expands into the layout switch: **Float**, **Auto Tiling** or **Scrollable**.
The magnifier opens Quick Commands and the gear opens Vaela Settings.

- **Auto Tiling:** drag a window edge to resize; neighbours share the new boundary.
- **Scrollable:** the focused column sits in the middle of the screen, so new
  windows open centred. Drag a column's edge to change its width; Vaela remembers
  each application's width for the next time it opens.
- **Float:** windows go back to where they were before Vaela arranged them.

Dialogs, pinned, minimized and fullscreen windows are never arranged.

With more than one monitor, each one tiles its own windows: in Auto Tiling every
monitor has its own grid, and in Scrollable its own strip that scrolls on its own.
A window stays on its monitor until you drag it to another or use KWin's
*Window to Next Screen*. A Scrollable column that is wider than its monitor, or
peeks past its edge, is cut off at that edge rather than showing on the next
monitor, and clicks there go to that monitor's own windows. In Auto Tiling an uneven
last row shares the full width, so the gap you set is the only space between windows.

Karousel is suspended while the Vaela session runs, so two tiling managers cannot
repeatedly resize the same windows. Its saved Plasma setting stays unchanged.
This protection can be turned off under **Window management** in Vaela Settings.
Dialogs and other transient windows stay floating.

### Workspaces

Push the pointer against the **right edge**. Click a tab to switch, use **⋮** to
rename or remove a workspace, and **New workspace** to add one. Hover a tab to see
its window titles. The gestures → ↑ and ← ↑ send the window under the stroke to the
next or previous workspace.

### Radial menu

Hold the **right mouse button** still for **half a second** (adjustable in Vaela
Settings, from 0.15 to 2 seconds) and the radial menu opens around the pointer. A quicker right-click opens the application's own context
menu as usual, when you release the button.

Keep holding, move onto an item (it grows and the centre reads *Release to open*)
and release the button. Releasing over the centre keeps the menu open so you can
pick an item with a left click instead. **Escape** closes it. **Meta+Ctrl+M** opens
it at the pointer from the keyboard (on a monitor Vaela does not run on, it opens on
one it does).

### Mouse gestures

Hold the right button and draw. A quick right-click still opens context menus,
and **Shift+right-drag** passes camera controls through to the application.
Shift can be pressed before or after the right button; the drag stays passed through
until the button is released, even if Shift is released first.

Some applications need the right button without Shift: Unreal Editor turns its
viewport camera off while Shift is held. Apps listed under *Apps whose 3D view keeps
the right button* (starting with `UnrealEditor`) get every right-button press at once.
When the app takes the pointer to steer its camera, as Unreal's viewport does, Vaela
stays out of that drag; elsewhere in the window a drawn stroke still runs its gesture
once the button is released. The radial menu doesn't open over these apps.
Apps listed under *Apps that keep the right button* get it everywhere, with no
gestures or radial menu. Both lists hold window classes or desktop file names.

Full-screen windows, such as games and video players, are left alone: the right
button goes straight to them, with no gestures or radial menu, and the handles of
the layout switch and workspace bar are hidden on a monitor while its topmost
window is full screen.

| Stroke | Default action |
|---|---|
| ← / → | Previous / next workspace |
| ↑ | Maximize or restore the window |
| ↓ | Close the window under the stroke |
| ↓ → | Close the window |
| ↑ ↓ | Cycle the layout |
| ↓ ↑ | New terminal |
| ↑ ← | Activities |
| ↑ → | Quick Commands |
| → ↑ / ← ↑ | Send the window to the next / previous workspace |

### Keyboard

| Keys | Action |
|---|---|
| F2 | Quick Commands |
| Meta+Ctrl+S | Vaela Settings |
| Meta+Ctrl+M | Radial menu |
| Meta+Ctrl+Space | Cycle the layout |
| Meta+← / → | Focus the window to the left / right (Auto Tiling and Scrollable) |
| Meta+Alt+← / → | Focus the previous / next window |
| Ctrl+Meta+← / → | Move the column left / right (Scrollable) |
| Meta+Plus / Minus | Widen / narrow the active column |
| Meta+Ctrl+Alt+arrows | Resize columns and rows |

In Scrollable and Auto Tiling, Vaela's layout keys (Meta+arrows, Meta+Plus/Minus
and Ctrl+Meta+arrows) take priority over Plasma's quick tiling, zoom and workspace
keys that use the same combinations.

F2 opens Quick Commands by default. To use F2 for file renaming instead, change
or remove the Quick Commands binding in Vaela Settings. Dolphin's Rename menu
action also works with the default binding.

Every key in the table can be changed under **Keyboard shortcuts** in Vaela
Settings: click a shortcut and press the new keys (**Esc** cancels, **Backspace**
removes it). If another application or Vaela action already uses them, Vaela says
which and asks before taking them over; the arrow button next to a changed
shortcut puts the default back. The global ones also show up in Plasma's
shortcut settings under *Vaela*.

### Multiple monitors

By default Vaela runs on the **primary monitor**, the one with priority 1 in
System Settings → Display & Monitor, and moves with it when you change which one that is. Under
**Monitors** in Vaela Settings you can pick **All monitors** or **Chosen
monitors** and switch each one on or off.

On each of those monitors you get the layout switch, the workspace bar, mouse
gestures and the radial menu, and windows follow the workspace's layout. On the
others windows float and right-click works as in plain Plasma. Quick Commands and
Settings open on the monitor you are using, if Vaela runs there.

### Workspace backgrounds

Each workspace can have its own **video or picture** as its background. Choose
one under **Backgrounds** in Vaela Settings, or from a workspace's ⋯ menu in the
workspace bar (*Background…*). The copy button uses a background for every
workspace, and the bin removes it. Switching workspaces crossfades between them,
and a video carries on where it left off when you come back.

Workspaces without a background keep your Plasma wallpaper. While any workspace
has one, Plasma's desktops use the *Vaela Workspace Backgrounds* wallpaper, which
shows your old picture on the others (change it in Plasma's *Configure Desktop
and Wallpaper*). Once you remove the last background, your previous wallpaper
comes back. Backgrounds appear on the monitors Vaela runs on.

Click a workspace in the list to change **its** options; *Use on every workspace*
copies them to the others.

| Option, per workspace | What it does |
|---|---|
| Scaling | *Fill* (crop to the screen), *Fit* (letterbox) or *Stretch* |
| Mute / Volume | Videos are silent by default. Sound plays on Plasma's default output, follows it when you switch (to headphones, say), and comes from one monitor only |
| Playback speed | 0.25× to 2× |
| Dim / Blur | Darken or soften the background so icons stay readable |

| Option, all workspaces | What it does |
|---|---|
| Crossfade between workspaces | 0 to 2 seconds |
| Pause videos while windows cover the screen | On by default |
| Pause videos while any window is open | Off by default |
| Pause videos even when their sound is on | Off by default, so a video you are listening to keeps playing behind windows |
| Pause videos on battery | On by default |

Videos play through Qt Multimedia and FFmpeg, with hardware decoding where the
graphics driver offers it. WebM (VP9, AV1) plays everywhere. MP4 (H.264, HEVC)
needs a full FFmpeg build, which Bazzite ships and Fedora gets from RPM Fusion
(`ffmpeg-libs`); pictures can be PNG, JPEG, WebP, AVIF, JPEG XL, SVG, BMP or an
animated GIF. A file that will not play shows the Plasma wallpaper instead.

Backgrounds can also be set from a script:

```bash
qdbus-qt6 org.vaela.Shell /Shell setBackground 2 file:///home/you/Videos/rain.webm
```

## Customizing

Vaela keeps its Plasma shell layout and panel settings in
`~/.config/vaela-plasma/`. The regular Plasma session uses `~/.config/`.
Existing shell settings are copied on Vaela's first launch; other user settings
are inherited as defaults. This separation does not change system account files
or their permissions.

At shell startup, Vaela also repairs a missing Plasma image when it can recover
the desktop's saved fallback or a single orphaned wallpaper entry. Existing
wallpaper choices are preserved. Each repaired layout is backed up alongside
the original with a `.pre-vaela-wallpaper-repair` suffix. This applies to both
the regular Plasma layout and Vaela's private copy; log out and back in after
upgrading to apply it.

Open **Vaela Settings** (Meta+Ctrl+S, the gear in the layout switch, or the
radial menu) to set the gap between windows, choose workspace backgrounds, turn
gestures on or off, change the stroke length and the radial menu's hold time,
rebind every gesture and keyboard shortcut, and choose the monitors Vaela runs on.

**Customize radial menu…** edits the radial menu:

- **Add Application** lists installed applications; the name and icon are filled in.
- **Add Command** runs any shell command, optionally in a terminal.
- **Edit** changes the name, command or image. Pick a system icon or your own PNG,
  JPEG, SVG, WebP or BMP; Vaela copies it into `~/.local/share/vaela-shell/radial-icons/`.
- The arrows reorder items and the bin removes one. Menus with more than eight
  items get extra pages.

Settings, gesture bindings, layout keys, workspace backgrounds, the radial menu and
remembered column widths live in `~/.config/vaelarc`; the global shortcuts live with Plasma's, in
`~/.config/kglobalshortcutsrc`.

## Building

### Arch Linux / CachyOS

Install the build dependencies (the KDE development headers come with their libraries):

```bash
sudo pacman -S --needed base-devel cmake ninja extra-cmake-modules vulkan-headers
./scripts/build-arch.sh --syncdeps
```

The script builds the current checkout, runs the tests with Qt's offscreen backend,
then writes the package to `packages/`. Run it as your normal user; makepkg asks
for sudo only when dependencies need installation. `VAELA_BUILD_JOBS=4` changes
the default of two compiler jobs. The generated PKGBUILD and checksum-verified
source archive are in `build/arch-package/` for inspection or rebuilding.

Run the integration tests in a private KWin session:

```bash
VAELA_NATIVE=1 ./scripts/test-headless.sh
```

### Fedora

Everything builds in a Fedora [distrobox](https://distrobox.it): `vela-dev` for
Fedora 45, with its home in `.devbox/home` inside the checkout. Prefix any script
with `FEDORA=44` to use a Fedora 44 container (`vela-dev-f44`, `.devbox/home-f44`)
and build Fedora 44 RPMs instead.

```bash
./scripts/dev-container.sh
```

```bash
FEDORA=44 ./scripts/dev-container.sh
```

Build the RPM into `rpms/`:

```bash
./scripts/build-rpm.sh
```

Run Vaela in a window on your current desktop, with a throwaway home:

```bash
./scripts/run-nested.sh --fresh
```

Run the tests, including a private software-rendered KWin session:

```bash
./scripts/test-headless.sh
```

## How it works

| Part | What it does |
|---|---|
| `session/startvaela` | Starts Plasma's Wayland session with Vaela's defaults (`/usr/share/vaela/xdg`) layered under your own `~/.config`, and carries settings over from the pre-0.5 "Vela" names |
| `src/plugin.cpp` | KWin plugin: gestures, the right-click hold, layouts, shortcuts, and the `org.vaela.Controller` D-Bus service. It is active only when `VAELA_SESSION=1`, which `startvaela` sets |
| `src/shell.cpp`, `src/*.qml` | `vaela-shell`: the layout switch, workspace bar, radial menu, Quick Commands and Settings, as layer-shell surfaces. It autostarts from `/etc/xdg/autostart` and exits unless the plugin's D-Bus service appears, so other sessions are unaffected |
| `src/clip.cpp` | The `vaelaclip` KWin effect: draws each tiled window only on its own monitor |
| `wallpaper/org.vaela.background`, `src/background.cpp` | The *Vaela Workspace Backgrounds* Plasma wallpaper and its `org.vaela.background` QML module, which follows the plugin's `backgroundsChanged` signal and UPower's battery state |
| `lookandfeel/org.vaela.desktop` | Plasma look-and-feel package with Vaela's colours and first-login panel layout |
| `packaging/vaela-desktop.spec` | The RPM |

## Known limitations

- Each build is tied to one KWin version and has to be rebuilt after KWin updates.
- The workspace bar shows window titles; live thumbnails and workspace stacks are
  not done yet.
- A screenshot of the whole desktop at once (Spectacle's *Entire Desktop*) shows
  Scrollable columns reaching over a neighbouring monitor; screenshots of one
  monitor show it as it looks.

## License

Vaela is free software under the **GNU General Public License, version 2 or (at
your option) any later version** ([`LICENSES/GPL-2.0-or-later.txt`](LICENSES/GPL-2.0-or-later.txt)).
The KWin plugin is built against KWin's own GPL-2.0-or-later code, so Vaela must
be distributed under a GPL-compatible licence; GPL-2.0-or-later matches KWin and
keeps Vaela compatible with Qt's LGPL-3.0. Licensing follows the
[REUSE](https://reuse.software) conventions: source files carry SPDX headers and
`REUSE.toml` covers the rest.

Vaela is an independent project. It is not affiliated with or endorsed by
Vivaldi Technologies, KDE e.V. or Universal Blue. Vivaldi, KDE and Plasma are
trademarks of their respective owners.

## Credits

- [KDE Plasma and KWin](https://kde.org/plasma-desktop/), which Vaela builds on.
- [Vivaldi](https://vivaldi.com), whose gestures and tab bar inspired the design.
- [Kando](https://kando.menu), whose menu editor inspired the radial menu editor.
