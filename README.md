<p align="center">
  <img src="app/res/deskport.svg" alt="DeskPort" width="128" height="128">
</p>

<h1 align="center">DeskPort</h1>

<p align="center">
  An independent remote desktop workspace with its own client and host.<br>
  Keep your remote desktop ready in the background, bring it onto your current
  workspace with one action, and tuck it away without reconnecting.
</p>

> **Pair a DeskPort client with a DeskPort host.** DeskPort device binding is
> incompatible with stock Sunshine on the host side and stock Moonlight on the
> client side. Full desktop host packages include DeskPort's patched Sunshine host.

---

## Main features

**2.9.4 stable desktop release:** This update introduces the cross-platform terminal remote desktop CLI
(`deskport key` / `deskport connect`), major HTTPS Browser Access improvements
(bidirectional clipboard, live quality switching, non-disruptive drawers,
Tailscale zero-code fixes and top-center popover toasts), and KWin 6.8 virtual-display
fallback.

- **One desktop app for viewing and sharing.** The DeskPort host includes adapted,
  patched Sunshine code, device approval and independent credentials and settings.
  macOS, Windows and Linux host packages include it.
- **A workspace that follows your client.** Adaptive sizing on compatible macOS
  and KDE hosts, HiDPI, portrait/landscape mobile layouts and per-device size tuning.
  Size changes briefly reconnect video; they are not seamless encoder changes.
- **Choose the host display policy.** Virtual primary with mirrored screens,
  virtual primary with other screens disabled, or an extended workspace on capable
  hosts. DeskPort restores the saved layout when the session ends.
- **Move between authorized devices.** Confirm before taking over an active
  session; the displaced client receives an authenticated takeover explanation.
- **Keep desktop work within reach.** Hide and recall a connected viewer, release
  remote input when hidden, and disconnect viewing independently of local sharing.
- **Save settings per computer.** Picture, audio, input, desktop tuning and address
  editing stay with the device; cards, pins, themes and localized interfaces.
- **Share desktop clipboard content on demand.** Text updates immediately;
  supported images and files are fetched when requested, between opted-in bound
  desktop peers.
- **Native mobile controls.** iPhone/iPad and the Android client offer
  touch/trackpad input, keyboard controls and direct entry into the remote desktop.
- **Optional login startup and macOS recovery.** These require an active graphical
  login and system approval; they do not unlock FileVault or log in for you.

## Interface preview

Historical preview of DeskPort **0.7.6** running on macOS, captured on 2026-10-27
with the Simplified Chinese interface.
Click a panel for the full-size image.

[![DeskPort 0.7.6 device list on macOS](docs/media/devices-macos-076.jpg)](docs/media/devices-macos-076.jpg)

The macOS client connected to a Windows 11 Pro test machine, showing
Windows System Information:

[![DeskPort macOS client displaying Windows 11 System Information](docs/media/windows-system-information-macos-076.jpg)](docs/media/windows-system-information-macos-076.jpg)

| Appearance and keyboard shortcuts | Built-in manual |
| --- | --- |
| [![DeskPort 0.7.6 settings on macOS](docs/media/settings-macos-076.jpg)](docs/media/settings-macos-076.jpg) | [![DeskPort 0.7.6 built-in manual on macOS](docs/media/manual-macos-076.jpg)](docs/media/manual-macos-076.jpg) |

## Supported platforms

Release availability below
does not certify every feature on every GPU or OS session.

| Platform | Role | Release status |
| --- | --- | --- |
| macOS Apple Silicon, macOS 26+ | Viewer + host + native virtual display | **2.9.4**; Developer ID signing and Apple notarization required |
| Linux x86_64 | Viewer + host; adaptive workspace on capable KWin, Mutter and Hyprland hosts | **2.9.4** |
| iPhone / iPad, iOS/iPadOS 15+ | Client only | App Store; newer builds tested separately in TestFlight |
| Android 8.0+ | Client only | **2.9.1 (71)** · Google Play closed testing in progress |
| Windows x64 | Viewer + host + virtual display | **2.9.4**; full installer hosts; application and installer unsigned |
| Linux ARM64 / Intel Mac | Not qualified | No verified release package |

**2.9.0 package verification (historical):** The exact macOS artifacts passed Developer ID
signing, Apple notarization and Gatekeeper verification after ZIP extraction.
Native Windows checks covered the exact Setup upgrade, startup, service,
`serverinfo` and Defender scan; the application and installer remain unsigned,
and the portable ZIP is viewer-only. Linux records cover package, VM, container
and startup checks; Flatpak is viewer-only. These checks do not establish full
physical streaming, input, display transitions, HDR, clipboard or every hardware
combination. Historical results retain their original versions and sources.

> **Windows antivirus notice:** Antivirus software may flag DeskPort's Windows helper components as a false positive.
> Keep Defender enabled.

Hardware drivers and compositor support determine hosting capabilities. KDE virtual-display hosting needs
compositor permission entries. Host input still requires device permissions. Mobile apps do
not host desktops.
A source definition or successful compilation alone is not a supported platform.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [DeskPort-2.9.4-windows-x64-setup-full.7z](../../releases) | Run installer → launch DeskPort |
| **Linux x64** | [DeskPort-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [DeskPort-2.9.4-macos-arm64.dmg](../../releases) | Open DMG → drag to Applications |

The device list, connection controls and remote desktop share one persistent
window. Configure its global recall shortcut in Settings.

**macOS:** Grant Screen Recording and Accessibility permissions to use host features.

**Windows:** The application and installer are unsigned.

Before an upgrade, stop sharing and fully quit the old DeskPort instance using
its **Quit** action, such as the tray menu. Closing the window may only hide it.
Launch DeskPort as your ordinary user after installation.

For hosting, use the normal logged-in graphical session and configure the
capture and input prerequisites.
Test sharing with a client on your intended LAN or VPN before enabling optional
login startup. Installation does not configure network reachability or
grant host input access.

### Connect your devices

Start Sharing on the **DeskPort host**, select it on the **DeskPort client**, and
approve the device on the host. The desktop app retains a separate legacy PIN
option alongside DeskPort device binding.
Both devices need a working network path: use a LAN or your own VPN such as
Tailscale. DeskPort does not provide an account service, hosted desktops, a relay
or a network tunnel.

**Browser access:** DeskPort desktop hosts serve an HTTPS remote desktop with a
30-second sign-in code, optional browser pairing for seven days, adaptive sizing
and fullscreen. This connects to the DeskPort host.

New manual addresses default to DeskPort's port `48989`. If different, use the
port shown on the DeskPort host's sharing page. Saved/discovered DeskPort
endpoints retain their own ports. No personal host or pairing credential is included or imported from Moonlight.
`deskport doctor` checks hosting prerequisites;
`deskport status --json` inspects the running instance without opening a window.

### Terminal quick connect (SSH key)

From any DeskPort desktop host (macOS, Linux, or Windows), generate a
single-use, five-minute connect key over SSH or a local terminal:

```sh
deskport key
```

Then open the remote desktop directly inside your local terminal (or add
`--window` for a native DeskPort GUI window):

```sh
deskport connect dpk1.<KEY>
ssh user@host deskport key --raw | deskport connect -
```

Terminal mode auto-selects Kitty Graphics (shared memory or compressed direct),
Sixel, or 24-bit Unicode half-blocks, forwards mouse and keyboard input, resizes
the remote virtual display with your terminal, and exits cleanly with
`Ctrl+] Ctrl+]`.

<details>
<summary>Historical desktop release notes and verification</summary>

**0.7.3 stable (historical verification):** This desktop update introduced a shared 22-locale UI
catalog alongside additional desktop legacy translations, browser language
switching, Windows signed-in sharing without repeated
UAC, virtual-display system scaling, Linux runtime repairs, guarded Hyprland/X11
workspaces, Wayland clipboard fallbacks, optional local IME and square device cards.
Exact-package checks cover macOS distribution trust, Windows payloads,
native CLI and protected antivirus scanning, and Linux runtime/package scenarios.
Earlier native and integration results retain their original source identities.

**0.7.2 stable (historical verification):** The desktop release
combined resize, remote-streaming, data-saver and Linux runtime improvements.
Its 21 assets include packages, corresponding sources, relinking materials and
verification records.
The final AppImage passed a fresh Bazzite KDE Wayland VM check with normal FUSE
startup, matching viewer/helper/recovery runtimes and verified cleanup; physical
GPU and real streaming acceptance remain separate.

Windows Setup passed an upgrade from 0.7.1 with configuration and pairing
preservation checks. Disconnected local GUI checks covered shortcut launch,
Settings/About, close-to-tray, recall and Quit. Uninstall and planned real
streaming/input acceptance remain untested. An automation focus race caused an
unintended connection to an existing paired host; subsequent checks confirmed
zero active sessions, no reserved lease and the original display layout restored.
The incident is not streaming acceptance, and diagnostics cannot establish that
no remote input was transmitted.

**Earlier candidates:** 0.7.2-rc.1
introduced faster resize reconnects, blurred transitions and smoother macOS drags;
0.7.2-rc.2
added the Bazzite AppImage fixes.

</details>

## Comparison with similar products

This is a workflow and platform comparison, checked against the linked official
documentation on **2026-09-20**, not a latency or image-quality benchmark. Product
features and platform limits may change.

| Aspect | DeskPort | Moonlight + Sunshine | RustDesk | Parsec |
| --- | --- | --- | --- | --- |
| Main workflow | Persistent remote desktop workspace, adaptive sizing and device handoff | Game/desktop streaming through separate client and host apps | General remote control and support | Interactive remote desktop and collaboration |
| Desktop host platforms | macOS Apple Silicon, Linux x86_64 and Windows x64 | Windows, macOS, Linux and FreeBSD, subject to platform limits | Windows, macOS and Linux | Windows and macOS; Linux cannot host |
| Desktop clients | macOS Apple Silicon, Linux x86_64 and Windows x64 | Windows, macOS and Linux, among others | Windows, macOS and Linux | Windows, macOS, Linux and supported Chromium browsers |
| Mobile clients | iPhone/iPad (App Store) · Android (GitHub APK) | iOS/iPadOS and Android | iOS/iPadOS and Android; iOS cannot host | Android; no iOS/iPadOS client |
| Setup model | Bundled host in native desktop packages; approve devices in DeskPort | Install and configure Sunshine separately, then pair Moonlight | Public server infrastructure or a self-hosted server | Parsec account and application |
| Network/service model | Bring your own LAN/VPN reachability; no DeskPort relay | Self-hosted streaming; configure network reachability | Public infrastructure or self-hosted OSS/Pro server | Parsec account/service infrastructure |
| Source and distribution | GPL desktop, free desktop packages; paid Apple app distributed separately | Open-source clients and host | Open-source client and OSS server; commercial Pro server option | Proprietary application/service |

Sources: [Moonlight](https://moonlight-stream.org/),
[Sunshine installation and platform support](https://docs.lizardbyte.dev/projects/sunshine/latest/md_docs_2getting__started.html),
[RustDesk clients](https://rustdesk.com/docs/en/client/),
[RustDesk self-hosting](https://rustdesk.com/docs/en/self-host/),
[Parsec platform compatibility](https://support.parsec.app/hc/en-us/articles/32381568346644-Hardware-and-Software-Compatibility),
[Parsec Linux setup](https://support.parsec.app/hc/en-us/articles/32381552552340-Install-Parsec-App-on-Linux).
DeskPort's current platform limits are listed above; this table does not imply
feature parity across every OS or a measured performance advantage.

## What is different from Moonlight?

- DeskPort client and bundled host with device approval, takeover and per-device
  settings.
- Sessions stay connected while the viewer is hidden; recall it from the tray/menu bar.
- HTTPS browser access served by desktop hosts.
- Separate `deskport` executable, `DeskPort` Qt settings namespace and
  `io.github.keithxc.DeskPort` Linux application ID.
- Windowed streaming and absolute-pointer control by default.
- Mute on focus loss; game optimization, gamepad mouse, multi-controller mode,
  background gamepad input and Discord presence disabled by default.
- No upstream Moonlight update prompts for this independent application.

The desktop interface provides device, sharing and settings pages, with language
selection and separate host permissions. Closing the viewer keeps its session available and opens the device list.
An active device offers Return to desktop; other devices show details until the
current session is disconnected. Pin frequently used devices and choose a compact
list or cards. Appearance follows the system, with light and dark overrides.

## Platform scope

See the [platform table](#supported-platforms) above for release state per
platform. Desktop releases cover macOS Apple Silicon, Linux x86_64 and Windows x64
as both viewer and host; mobile apps are clients only.

Client platform support and host support are separate: a Mac host does not require
a DeskPort Mac client. Hardware decode, live input, image quality and recall latency need real
session testing; a successful build does not establish them.

## Project status and remaining acceptance

Desktop **2.9.4** is the current stable PC release. Implemented features and
package checks are distinct from full physical acceptance. Repeatable
**50 hide/show cycles**, current-workspace recall and reliable local input
release remain acceptance criteria for the exact client/host combination.
Measure fresh-frame latency and background resource use separately from window
appearance; historical passes do not establish current hardware results.
Seamless remains experimental and deferred from stable support.

## Daily desktop controls

Closing a window keeps DeskPort running in the tray/menu bar. Use **Open DeskPort**
to recall it, **Disconnect viewer** to end only the current connection, or
**Quit DeskPort** to exit the service. Local sharing continues when a viewer closes.

**Meta + '** (apostrophe) performs the same window toggle as a left click on the
tray icon: hide the foreground viewer, recall the latest session, or toggle the
device list when no session is active. Meta means Command on macOS and the
Windows/Super key on Windows/Linux. The app must be running. Hiding releases
remote input and keeps the connection alive.

Wayland uses the desktop's GlobalShortcuts portal; its permission dialog may ask
you to approve the binding, and desktop shortcut settings can override it. X11,
Windows and macOS register with their native shortcut APIs. An occupied binding,
an unsupported keyboard layout or a missing portal leaves the tray controls
available and logs the registration failure. No system shortcut configuration is
rewritten. Set `DESKPORT_DISABLE_GLOBAL_SHORTCUT=1` to skip registration for an
isolated run.

Plain-text clipboard sharing and system-shortcut capture are enabled by default on
both bound devices. Setting changes apply after reconnecting. Only new copies are
shared, up to 1 MiB. Supported images and files are fetched on demand between
compatible opted-in desktop peers. In desktop pointer
mode, keyboard routing follows the pointer inside the focused video.
**Ctrl+Alt+Shift+Z** releases input;
**Ctrl+Alt+Shift+Q** disconnects the viewer. Click inside to regain input after
explicit release. OS-reserved shortcuts depend on the desktop compositor.

Login startup and recovery require an active graphical login session.

## License and attribution

DeskPort is an independent derivative of Moonlight Qt,
initially based on v6.1.0. It is not an official Moonlight or Sunshine release.
Moonlight provides the inherited streaming foundation. The DeskPort host uses
adapted, patched Sunshine code, bundled
in the macOS, Windows and Linux host packages (not the viewer-only Flatpak) and
supplied by the Linux Nix package. Separately installed Sunshine services keep
their own settings and credentials.

GPL-3.0-or-later; see LICENSE, retained source notices and the
license of each vendored dependency listed in docs/VENDORED.md. Original documentation is preserved in
README.upstream.md.

### Diagnostics and feedback

Diagnostic logs are enabled by default. Reproduce the issue,
then create a logs ZIP and open a GitHub issue draft. Review the ZIP before attaching
it: GitHub issues are public, and DeskPort does not upload or submit anything for
you.
