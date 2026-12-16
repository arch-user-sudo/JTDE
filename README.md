# JTDE

## Preview

![Preview](src/re-preview.gif)

[Watch the full video](src/re.mp4)

JTDE is the meta-repository for the JT desktop environment: a family of
small, Wayland-native C programs that together form a complete desktop
(compositor, bar, greeter, settings, apps and system services). Every project
is a separate repository; `jtupdate` manages all of them and keeps the
checkouts in `~/jtupdate/repos/<slug>`.

---

## Categories at a glance

| Category | Repositories | What it covers |
| --- | --- | --- |
| **Desktop shell & session** | `jtlabwc`, `JTLab`, `jtgreeter`, `jtsettings` | The compositor, the status bar, the login/lock screen and the settings app |
| **Everyday apps** | `jterm`, `jtfiles`, `jtimv`, `jtwpi` | Terminal, file manager, image viewer and the desktop icon layer |
| **Hardware & network panels** | `jtnetworks`, `jtspeedtest` | Wi-Fi/Bluetooth control and a network speed test |
| **System services & integration** | `jtpolkit`, `jtportal` | Polkit authentication agent and the XDG desktop portal backend |
| **Maintenance** | `jtupdater` | The graphical updater that pulls, builds and installs everything |

<details>
<summary><b>Suggested GitHub topics (the category chips on each repo page)</b></summary>

| Repository | Suggested topics |
| --- | --- |
| `jtlabwc` | `wayland` `wlroots` `compositor` `window-manager` `c` `linux` |
| `JTLab` | `wayland` `status-bar` `wlroots` `desktop-shell` `pipewire` `c` |
| `jtgreeter` | `wayland` `greeter` `login-manager` `lockscreen` `pam` `c` |
| `jtsettings` | `wayland` `settings` `desktop-environment` `cairo` `c` |
| `jterm` | `wayland` `terminal-emulator` `foot` `c` |
| `jtfiles` | `wayland` `file-manager` `cairo` `udisks2` `poppler` `c` |
| `jtimv` | `wayland` `image-viewer` `cairo` `ffmpeg` `c` |
| `jtwpi` | `wayland` `desktop-icons` `wlr-layer-shell` `cairo` `c` |
| `jtnetworks` | `wayland` `networkmanager` `bluetooth` `bluez` `wifi` `c` |
| `jtspeedtest` | `wayland` `speedtest` `libcurl` `cloudflare` `c` |
| `jtpolkit` | `wayland` `polkit` `authentication-agent` `c` |
| `jtportal` | `wayland` `xdg-desktop-portal` `dbus` `file-chooser` `c` |
| `jtupdater` | `wayland` `updater` `polkit` `package-management` `c` |

</details>

---

## Shared design language

The JT apps are deliberately consistent, so learning one teaches you most of
the others:

- **Wayland-native, drawn by hand.** The apps are Wayland clients rendered with
  **Cairo + Pango**; there is no X11, GTK or Qt in the UI (JTLab additionally
  uses GLib/GIO, PipeWire and libsoup; `jtlabwc` is itself the compositor).
- **One palette.** Background `#030303`, foreground `#FFFFFF`, borders
  `#404040`, the amber accent `#E8A03C` by default, success green `#66B366`,
  and the Liberation font family.
- **The accent follows the wallpaper.** JTLab derives the accent from the
  current wallpaper and pushes it to every running companion window over
  their control sockets. Apps also read it from `/etc/jt/accent.conf`, and any
  app can be started with an explicit `#RRGGBB` accent (or `rainbow` for an
  eight-second hue cycle).
- **A `<name>ctl` companion for every app.** Each program listens on a Unix
  socket in `$XDG_RUNTIME_DIR` (`<app>-ctl.sock`) and ships a small CLI that
  speaks to it: `accent`, `rainbow`, `fonts`, `quit`, plus app-specific
  commands (`tab`, `update`, `stop`, `menu`, `wallpaper`, ...).
- **Shared config files.** `/etc/jt/accent.conf`, `/etc/jt/rainbow.conf`,
  `/etc/jt/fonts.conf` and `/etc/jt/terminal.conf` are the system-wide sources
  of truth; `~/.config/jt/` holds per-user state (`appearance.conf`,
  `startup.conf`, `profile.config`).
- **Desktop integration.** Binaries and `*ctl` tools go to `/usr/local/bin`,
  icons to the hicolor theme, plus `.desktop` entries and (for services)
  OpenRC/systemd unit files.

---

## The projects

### Desktop shell & session

#### `jtlabwc` - the Wayland compositor
A wlroots-based Wayland compositor built as a monolithic `jtlabwc.c` on top of
an amalgamated `wlroots.c`. It provides the session itself: window
management, input, output handling, client-side decorations and rendering -
everything else runs inside it. The focused window gets an animated
accent-coloured border and menus get a matching accent "lap" animation.
Display settings written by `jtsettings` (`position.conf`, `resolution.conf`,
`framerate.conf`, `orientation.conf`, `scaling.conf`, `fstearing.conf`) are
read at startup, and appearance options come from
`~/.config/jt/appearance.conf`. Optional build features are toggled in
`config.mk`: XWayland, the Vulkan renderer, fullscreen tearing, fractional
scaling and colour management. Licensed GPL-2.0.

- **Binaries:** `jtlabwc`, `jtlabwcctl`
- **Dependencies:** wayland-server, wayland-client, wayland-protocols,
  wayland-scanner, xkbcommon, libinput, pixman-1, libdrm, egl, gbm, glesv2,
  libudev, libseat, libdisplay-info, libliftoff, cairo, pangocairo, pango,
  harfbuzz, glib-2.0; optional XCB stack (xcb, xcb-dri3, xcb-present,
  xcb-render, xcb-renderutil, xcb-shm, xcb-xfixes, plus the xcb-xinput/
  composite/ewmh/icccm/res/shape modules for XWayland and the X11 backend)
  and vulkan

#### `JTLab` - the status bar and control centre
A bottom-docked status bar for wlroots compositors using
`wlr-layer-shell`, packed with functionality: a fuzzy-searchable app launcher
built from `.desktop` files, pinned apps, the taskbar (grouped windows via
`wlr-foreign-toplevel-management`), a workspace indicator and popup
(`ext-workspace-v1`), a power menu, profile photo, PipeWire audio control, the
StatusNotifierItem system tray, a clock with calendar, a notification centre,
quick-action Wi-Fi/Bluetooth/airplane radio toggles, Open-Meteo weather (no API
key), an MPRIS mini music player, and a wallpaper browser that paints the
wallpaper itself as a background layer on every output. It also owns the
wallpaper-derived accent that the companion windows follow, the workspace
quick actions (screenshot via `wlr-screencopy` into `~/Screenshots`, recording,
lock, calculator, terminal), and a night-light filter applied through
`wlr-gamma-control`.

- **Binaries:** `jtlab`, `jtlabctl` (`jtlabctl menu`, `jtlabctl quit`, ...)
- **Dependencies:** wayland-client, wayland-cursor, wayland-protocols,
  wayland-scanner, cairo, pangocairo, glib-2.0, gio-2.0, gdk-pixbuf-2.0,
  libpipewire-0.3, libsoup-3.0, xkbcommon
- **Runtime:** a wlroots-based compositor; foot/footclient as the default
  terminal (configurable); NetworkManager/BlueZ for the radio toggles

#### `jtgreeter` - login screen and lockscreen
A Wayland greeter that also works as a lockscreen (`--lock`). It discovers
Wayland sessions in `/usr/local/share/wayland-sessions` and
`/usr/share/wayland-sessions`; **Ctrl+Tab** opens the session menu,
**Up/Down** or **Ctrl+Tab** changes the selection, **Enter** confirms and
**Esc** closes it. The chosen session is remembered in
`/var/lib/jtgreeter/session`. It manages PAM/logind sessions itself and ships
`jtgreeter.pam`, `jtgreeter.service` (systemd) and `jtgreeter.initd` (OpenRC).
`jtgreeterctl` controls the accent live; rainbow mode is read from the shared
`/etc/jt/rainbow.conf` (owned by `jtsettings`, only read by the greeter). A
one-off `jtgreeter rainbow` / `--rainbow` enables the cycle for that launch.

- **Binaries:** `jtgreeter`, `jtgreeterctl`
- **Dependencies:** wayland-server, wayland-client, wayland-protocols,
  wayland-scanner, xkbcommon, libinput, pixman-1, libdrm, egl, gbm, glesv2,
  libudev, libseat, libdisplay-info, libliftoff, cairo, pangocairo, pango,
  harfbuzz, glib-2.0, PAM (pam)
- **Runtime:** elogind or systemd-logind for session management
- **See:** [jtgreeter / login manager](#jtgreeter--login-manager) below for the
  boot-enabling steps and warnings

#### `jtsettings` - the settings app
The zen-styled settings application for jtlabwc, with pages for keybindings,
startup apps, default apps, input, displays, appearance, profile and about
(`--page <name>` opens one directly). It is where most of the shared
configuration is written:

- `~/.config/jt/startup.conf` (read by `jtstartup`)
- `~/.config/jt/profile.config` (weather location/unit and profile photo,
  read by JTLab; the photo is chosen through the XDG file-chooser portal)
- `~/.config/jt/appearance.conf` (read by jtlabwc, jtfiles and jtwpi)
- `position.conf`, `resolution.conf`, `framerate.conf`, `orientation.conf`,
  `scaling.conf`, `fstearing.conf` (read by jtlabwc)
- `/etc/jt/fonts.conf` - the interface font shared by every JT app
- `/etc/jt/terminal.conf` - jterm font and size, reloaded live over
  `jterm-ctl.sock`
- `~/.config/xdg-desktop-portal/portals.conf` - the default portal backend

It also owns `/etc/jt/rainbow.conf`. Most controls are a live GUI preview of
what the real desktops would configure.

- **Binaries:** `jtsettings`, `jtsettingsctl`, `jtstartup`
- **Dependencies:** cairo, pangocairo, wayland-client, wayland-protocols,
  wayland-scanner, xkbcommon, gio-2.0, gio-unix-2.0, gdk-pixbuf-2.0,
  libsoup-3.0
- **Runtime:** a desktop portal backend (e.g. jtportal) for the profile-photo
  chooser

### Everyday apps

#### `jterm` - the terminal emulator
A Wayland terminal emulator built as a single-file monolith from **foot**
(MIT; fcft and tllist are vendored in-tree). It installs its own `jterm`
terminfo entry, desktop entry, icons and man page. Font and size come from
`/etc/jt/terminal.conf` and are reloaded live over `jterm-ctl.sock` when
`jtsettings` changes them (jterm does not read `fonts.conf`). Feature toggles
include IME support and grapheme clustering.

- **Binaries:** `jterm`, `jtermctl`
- **Dependencies:** pixman-1, wayland-client, wayland-cursor,
  wayland-protocols, wayland-scanner, xkbcommon, fontconfig, cairo, harfbuzz,
  freetype2, libutf8proc (optional, enables grapheme clustering; epoll-shim on
  BSD), python3 (terminfo/srgb generation)
- **Runtime:** the `jterm` terminfo entry (installed by `make install`) and
  fontconfig fonts

#### `jtfiles` - the file manager
A small, zen-styled file manager: Wayland + xdg-shell + Cairo + Pango, no X11,
GTK or Qt. Icons are drawn in code with Cairo/Pango and follow the live accent;
image/video thumbnails are rendered with ffmpeg and PDFs with poppler straight
into Cairo; drives are handled through udisks2 (mounting goes through Polkit).
It has a classic right-click context menu, copy/cut/paste with a progress
window, trash and rename, a location field, back/forward history, icon and list
views, hidden-file toggle, smooth scrolling and full keyboard navigation.

- **Binaries:** `jtfiles`, `jtfilesctl`
- **Dependencies:** cairo, pangocairo, wayland-client, wayland-protocols,
  wayland-scanner, xkbcommon, udisks2, gio-unix-2.0, poppler-glib
- **Runtime:** the udisks2 daemon and a Polkit agent (`jtpolkit`) for mounting
  drives; ffmpeg for image/video thumbnails

#### `jtimv` - the image viewer
A Wayland image viewer in the JT Files style (same palette, accent
derivation, rainbow mode and classic right-click menu), built on
xdg-shell + Cairo/Pango. PNGs are decoded directly into Cairo so their stored
colours are shown untouched; other formats go through ffmpeg at view size with
a capped full-resolution decode parked in a worker thread until you actually
zoom. Albums come from the image's directory, navigation uses Viewnior-style
full-fit (small images are upscaled to fit), zoom is 1.1x steps around the
pointer from 0.02x to 20x, `0` re-fits, middle-drag pans, `F` toggles
fullscreen, and images can be dropped in from other apps. The right-click menu
offers **Set as wallpaper** - it keeps a private copy under
`~/.cache/Wallpapers/jtimv`, writes JTLab's
`~/.cache/wallpaper-browser/current.txt` state and sends JTLab a live
`wallpaper <path>` command - and **Close**. Window size is remembered in
`$XDG_STATE_HOME/jt/jtimv.conf`.

- **Binaries:** `jtimv` (installs `jtimv.desktop` + hicolor icons)
- **Dependencies:** cairo, pangocairo, wayland-client, wayland-protocols,
  wayland-scanner, xkbcommon
- **Runtime:** ffmpeg/ffprobe for non-PNG formats

#### `jtwpi` - the desktop icon layer
A desktop icon layer for wlroots compositors: a `wlr-layer-shell` surface that
draws icons for the files on your desktop. Raw Wayland + Cairo + Pango +
xkbcommon - no GTK, no gtk-layer-shell, no icon themes. Icons come from the
built-in Cairo set shared with jtfiles (`jticons.h`) and follow the shared
accent; GIO handles MIME detection and default apps; images, videos and PDFs
use the same ffmpeg/poppler thumbnail pipeline as jtfiles. Launch options
include an accent override, `rainbow`, `--desktop DIR` and `--hidden`; it reads
`/etc/jt/accent.conf` and `/etc/jt/fonts.conf` at startup, and `jtwpictl`
controls it live (`accent`, `rainbow`, `fonts`, `quit`).

- **Binaries:** `jtwpi`, `jtwpictl`
- **Dependencies:** wayland-client, wayland-protocols, wayland-scanner,
  cairo, pango, pangocairo, xkbcommon, gio-unix-2.0, poppler-glib
- **Runtime:** ffmpeg for image/video thumbnails

### Hardware & network panels

#### `jtnetworks` - Wi-Fi and Bluetooth control
A native Wayland network panel drawn with cairo + Pango, with two sidebar
tabs: **Wi-Fi** and **Bluetooth**. Wi-Fi state comes from NetworkManager via
libnm (SSID, IP, signal, security, asynchronous scanning, click-to-connect with
a password dialog, saved profiles kept listed even out of range, per-row
disconnect/forget). Bluetooth comes from BlueZ over GDBus: adapter and paired
device list, adapter picker, pair/connect/disconnect/trust/forget, and an
in-process `org.bluez.Agent1` for PIN, passkey, confirmation and authorization
prompts. Successful pair/trust/connect actions are remembered for automatic
reconnect retries while the panel runs. Real radio toggles go through libnm
and BlueZ; **no CLI helper** (`bluetoothctl`, `rfkill`, ...) is ever spawned.
`--tab wifi|bluetooth` opens straight onto a tab, and `jtnetworksctl` can
switch tabs, change the accent/rainbow or quit a running window.

- **Binaries:** `jtnetworks`, `jtnetworksctl`
- **Dependencies:** wayland-client, wayland-protocols, wayland-scanner,
  xkbcommon, cairo, pangocairo, fontconfig, libnm, gio-2.0 (GDBus)
- **Runtime:** NetworkManager for Wi-Fi and BlueZ for Bluetooth (both
  optional; the panel shows an off/empty state without them)

#### `jtspeedtest` - the network speed test
A small, zen-styled speed test client. It measures latency and jitter with six
warm HTTP round trips to Cloudflare, downloads up to 25 MB, uploads up to
10 MB (capped at 12 seconds) and reads the server location/IP from
Cloudflare's `cdn-cgi/trace`. The interface is an animated gauge with a slow
radial glow, drifting dust, expanding transfer rings and eased values; a static
frame can be rendered without a window via `--screenshot preview.png`. The
endpoints and payload sizes are `#define`s at the top of `jtspeedtest.c` if you
want to point it at your own LibreSpeed-style server.

- **Binaries:** `jtspeedtest`, `jtspeedtestctl`
- **Dependencies:** wayland-client, wayland-protocols, wayland-scanner,
  xkbcommon, cairo, pangocairo, libcurl
- **Runtime:** network access to Cloudflare's speed endpoints (or your own
  LibreSpeed-style server)

### System services & integration

#### `jtpolkit` - the Polkit authentication agent
A small, zen-styled Polkit authentication agent: it registers as the session's
agent and draws the password prompt whenever an application requests
authorization. Enter submits a password, Escape cancels; the window exists
only while an authentication request is outstanding. It is what makes
privilege prompts from jtfiles (mounting a drive) or jtupdate (installing)
appear graphically.

- **Binaries:** `jtpolkit`, `jtpolkitctl` (`accent`, `rainbow`, `fonts`, `quit`)
- **Dependencies:** wayland-client, wayland-protocols, wayland-scanner,
  xkbcommon, cairo, pangocairo, polkit-agent-1, polkit-gobject-1, glib-2.0,
  gio-2.0
- **Runtime:** polkitd

#### `jtportal` - the XDG desktop portal backend
Implements `org.freedesktop.impl.portal.desktop.jt`, the backend behind
`xdg-desktop-portal`. Supported interfaces:

- **FileChooser** - `OpenFile`, `SaveFile`, `SaveFiles` (`directory=true`
  selects a folder), honouring the app's `filters`, `choices`, `current_name`
  and `current_folder`
- **OpenURI** - `OpenURI`, `OpenFile`, `OpenDirectory`
- **Screenshot** - uses `grim`, `scrot` or ImageMagick `import`, returns a
  `file://` URI in Pictures
- **Print** - `PreparePrint` passes settings through; `Print` spools the file
  with `lp`
- **Settings** - appearance keys from the live accent and no-preference
  defaults

The chooser is deliberately compact (list/details views only); state lives in
its own `xdg-desktop-portal-jt.conf`, destructive actions are suppressed while
a request is open, and the process exits after the last request instead of
falling back to a file-manager UI. `make install` places `jt.portal`, the
D-Bus activation file and an optional user systemd unit; select the backend
with `src/jt-portals.conf.example` as
`~/.config/xdg-desktop-portal/portals.conf`. `jtportalctl` talks to
`$XDG_RUNTIME_DIR/xdg-desktop-portal-jt-ctl.sock` (`accent`, `rainbow`,
`fonts`, `quit`).

- **Binaries:** `jtportal`, `jtportalctl`
- **Dependencies:** cairo, pangocairo, wayland-client, wayland-protocols,
  wayland-scanner, xkbcommon, udisks2, gio-unix-2.0, poppler-glib
- **Runtime:** xdg-desktop-portal; grim, scrot or ImageMagick for screenshots;
  lp for printing

### Maintenance

#### `jtupdater` - the updater (`jtupdate`)
A Wayland-native repository updater styled like jtspeedtest and jtnetworks.
It clones or pulls the 13 managed repositories in the background, runs their
builds, and installs everything that changed in one elevated pass authorized
through **Polkit** (it re-executes itself through `pkexec` with a private
install plan; a cached `doas`/`sudo` timestamp is the silent fallback when
`pkexec` is unavailable). It shows per-repo and overall progress and records
failed or cancelled builds in `$HOME/.cache/jt/jtupdate` so they are retried on
the next run even when HEAD has not moved. Checkouts live in `<base-dir>/<slug>`
(default `~/jtupdate/repos`). JTLab's workspace popup has an **Updater**
button that launches it with the current wallpaper accent and forwards later
accent changes over the control socket.

- **Binaries:** `jtupdate`, `jtupdatectl` (`accent`, `rainbow`, `fonts`,
  `update`, `stop`, `quit`)
- **Dependencies:** cairo, pangocairo, wayland-client, wayland-protocols,
  wayland-scanner, xkbcommon
- **Runtime:** git, make, a C compiler and the dependencies of every repository
  it builds; `pkexec` plus a Polkit agent (or a cached doas/sudo timestamp) for
  installing
- **Controls:** Space/Enter check for updates or stop, Esc/q quit, drag the
  header, scroll the repository list; the window resizes down to 760x620

---

## Installation

### Quick start: `install-jt-binaries.sh`

`install-jt-binaries.sh` is an initial-install helper. On Arch,
Debian/Ubuntu and Fedora it installs the build dependencies, clones each
managed repo into `<base-dir>/<slug>`, builds it, and installs everything in
one elevated pass - a single password prompt.

```sh
./install-jt-binaries.sh --check          # list dependencies and their status
./install-jt-binaries.sh                  # install everything
```

Options: `--base-dir DIR` (default: `$HOME/jtupdate/repos`), `-h`/`--help`.
Environment: `JTUPDATE_BASE_DIR`, `JOBS` (default: `2`).

- `--check` reports the detected distro, the packages it would install, and
  the status of every required command and `pkg-config` module, then exits
  without changing anything.
- Distro families: Arch (Arch, Manjaro, EndeavourOS, Artix), Debian (Debian,
  Ubuntu, Mint, Pop!_OS) and Fedora (Fedora, RHEL, CentOS, Rocky, Alma). On
  other distros the dependencies are left alone and the build reports what is
  missing.
- It covers 12 repositories. `jtgreeter` is deliberately skipped (it is a
  login manager) - build and install it by hand if you want it.
- The dependency list includes `ffmpeg` and `ffprobe`, which jtimv invokes
  directly for image decoding. jtimv uses the existing Wayland, Cairo, Pango
  and xkbcommon modules; it does not need GTK or GdkPixbuf.

### Updating afterwards: `jtupdate`

Once the stack is installed, run the updater (`jtupdate`) - from the bar's
**Updater** button or directly - to pull, rebuild and reinstall only what
changed. See the `jtupdater` entry above.

### Building a single project by hand

Every repo is a plain `make` project:

```sh
cd ~/jtupdate/repos/jtfiles
make -j2
sudo make install     # PREFIX=/usr and DESTDIR are honoured
```

### Repository map

| Project | GitHub repository | Category |
| --- | --- | --- |
| `jtlabwc` | https://github.com/arch-user-sudo/jtlabwc | Desktop shell |
| `JTLab` | https://github.com/arch-user-sudo/JTLab | Desktop shell |
| `jtgreeter` | https://github.com/arch-user-sudo/jtgreeter | Desktop shell |
| `jtsettings` | https://github.com/arch-user-sudo/jtsettings | Desktop shell |
| `jterm` | https://github.com/arch-user-sudo/jterm | Everyday apps |
| `jtfiles` | https://github.com/arch-user-sudo/jtfiles | Everyday apps |
| `jtimv` | https://github.com/arch-user-sudo/jtimv | Everyday apps |
| `jtwpi` | https://github.com/arch-user-sudo/jtwpi | Everyday apps |
| `jtnetworks` | https://github.com/arch-user-sudo/jtnetworks | Hardware & network |
| `jtspeedtest` | https://github.com/arch-user-sudo/jtspeedtest | Hardware & network |
| `jtpolkit` | https://github.com/arch-user-sudo/jtpolkit | System services |
| `jtportal` | https://github.com/arch-user-sudo/jtportal | System services |
| `jtupdater` | https://github.com/arch-user-sudo/jtupdater | Maintenance |

### Where things live

| Path | Contents |
| --- | --- |
| `~/jtupdate/repos/<slug>` | Git checkouts (base dir overridable with `--base-dir` / `JTUPDATE_BASE_DIR`) |
| `/usr/local/bin` | Installed binaries and their `*ctl` control tools |
| `/usr/local/share/icons/hicolor` | App icons (SVG + PNG) |
| `/usr/local/share/applications` | `.desktop` entries |
| `/etc/jt/` | Shared `accent.conf`, `rainbow.conf`, `fonts.conf`, `terminal.conf` |
| `~/.config/jt/` | Per-user `appearance.conf`, `startup.conf`, `profile.config` |
| `~/.config/xdg-desktop-portal/portals.conf` | Selected portal backend |
| `$XDG_RUNTIME_DIR/<app>-ctl.sock` | Live control sockets for the `*ctl` tools |
| `~/.cache/jt/` | Updater build-failure cache |
| `~/.cache/wallpaper-browser/`, `~/.cache/Wallpapers/` | Wallpaper state shared by JTLab and jtimv |

---

## jtgreeter / login manager

Project dir: `~/jtupdate/repos/jtgreeter`.

### OpenRC (requires elogind installed and running at startup)

OpenRC is supported. From the jtgreeter checkout, run the install command with
the extra `greeter` target, then switch over your login manager immediately:

```sh
sudo make install greeter

# ** DISABLE YOUR CURRENT LOGIN MANAGER ** and enable jtgreeter:
sudo rc-service <your-current-login-manager> stop
sudo rc-update del <your-current-login-manager> default
sudo rc-update add jtgreeter default
```

`make install greeter` comments out the active `tty1` getty/agetty entries in
`/etc/inittab` (backed up to `/etc/inittab.bak.jtgreeter`) and reloads init
right away. **Do not reboot or log out before disabling your old login manager
and enabling `jtgreeter`**, or you may be left without a login prompt on
`tty1`.

### systemd

**Do not enable the systemd service.** systemd support is still experimental
and may cause issues on your system. Leave your current display manager in
place.

---

## Fun facts: line counts

Snapshot of the main source files in the current checkouts:

```text
jtlabwc
-----------------------
jtlabwc.c = 19729
jtlabwcctl.c = 197
wlroots.c = 125498

jtfiles
-----------------------
jtfiles.c = 12878
jtfilesctl.c = 159

jtwpi
-----------------------
jtwpi.c = 7855
jtwpictl.c = 143

jtupdate
-----------------------
jtupdate.c = 5365
jtupdatectl.c = 166

jtnetworks
-----------------------
jtnetworks.c = 9323
jtnetworksctl.c = 174

jtimv
-----------------------
jtimv.c = 4385

JTLab
-----------------------
jtlab.c = 23312
jtlabctl.c = 106

jtspeedtest
-----------------------
jtspeedtest.c = 3591
jtspeedtestctl.c = 159

jtportal
-----------------------
jtportal.c = 14980
jtportalctl.c = 162

jtgreeter
-----------------------
jtgreeter.c = 2498
jtgreeterctl.c = 131
wlroots.c = 76982

jtpolkit
-----------------------
jtpolkit.c = 3353
jtpolkitctl.c = 177

jterm
-----------------------
foot.c = 57361
jtermctl.c = 163

jtsettings
-----------------------
jtsettings.c = 11819
jtsettingsctl.c = 158
jtstartup.c = 219

TOTAL: 380 846 Lines of Code : )
```
