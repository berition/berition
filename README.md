<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
    <img src="banner-light.svg" alt="PSYberition: developer of Linux systems, Android apps, and custom tools. build --dont-settle" width="100%">
  </picture>
</p>

> I'd rather build the app I want than settle for the current meta. I manage my own
> Arch-based Linux distro, my own Android launcher, and when the software I want doesn't exist,
> I create it myself.

Everything below is software I wanted and couldn't find, built my way.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="divider-dark.svg">
    <img src="divider-light.svg" alt="" width="100%">
  </picture>
</p>

## How I work

- **Build it myself.** When the tool I want doesn't exist, or what's out there doesn't fit, I
  write my own.
- **Own the whole stack.** My own Arch-based Linux distro, my own Android launcher, and whatever
  else I need.
- **Care about the details.** Tests, CI and a documented release process on the projects I
  ship.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="demiarch-fetch-dark.svg">
    <img src="demiarch-fetch-light.svg" alt="demiarch-fetch: psyberition@demiarch, demiArch, Arch Linux, Limine, btrfs, standard / tiling / none desktops, Hyprland, matugen, 0BSD" width="100%">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="arcessa-fetch-dark.svg">
    <img src="arcessa-fetch-light.svg" alt="arcessa-fetch: psyberition@arcessa, Arcessa Launcher, Android 8.0+, Kotlin, Jetpack Compose (Material 3), about 1.5 MB, GPL-3.0, github / play / fdroid builds" width="100%">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="divider-dark.svg">
    <img src="divider-light.svg" alt="" width="100%">
  </picture>
</p>

## What I built instead

<table>
<tr>
<td width="50%" valign="top">

### [Arcessa Launcher][arcessa]

[![Latest release][arcessa-release-badge]][arcessa-releases]
[![License][arcessa-license-badge]][arcessa-license]
[![Build status][arcessa-ci-badge]][arcessa-ci]

My own Android launcher, built around search, with everything under your thumb.

Instead of pages of icons to swipe through, your recent apps and contacts stack from the
bottom of the screen, the app drawer starts at A, and one search bar is always within reach.
Type a few letters and go: to an app, a person, or a search in your browser, YouTube, Maps
or Spotify.

- Free and open source (GPL-3.0), with no analytics or tracking.
- About 1.5 MB installed. Kotlin and Jetpack Compose (Material 3), Android 8.0 or newer.

</td>
<td width="50%" valign="top">

### [demiArch][demiarch]

[![Latest release][demiarch-release-badge]][demiarch-releases]
[![License][demiarch-license-badge]][demiarch-license]
[![ISO build status][demiarch-iso-badge]][demiarch-iso]

My own Arch-based Linux distro: a semi-declarative setup, built to feel like Nix without
leaving Arch.

Instead of installing Arch by hand every time, flash a USB stick once, answer a few plain
questions, and get a complete system that you can keep current without flashing a new stick.

- Netinstall ISO and guided installer that select drivers from the detected hardware.
- Standard, tiling or no-desktop profiles on Hyprland; `demiarch update` keeps the system
  current.
- Includes the installer ISO. Shell, licensed 0BSD.

</td>
</tr>
</table>

### Software

When the software I want doesn't exist, I create it myself.

- [demiArch][demiarch]: my own Arch-based Linux distro, a semi-declarative setup built to feel
  like Nix without leaving Arch.
- [Arcessa Launcher][arcessa]: my own Android launcher, built around search, with everything
  under your thumb.
- [Steam Launch Commander][steam-launch-commander]: a standalone Steam launch wrapper, CLI, optional
  settings panel, and unlisted Millennium plugin for managing per-game launch environments on Linux.
- **More software**: additional software is in development.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="divider-dark.svg">
    <img src="divider-light.svg" alt="" width="100%">
  </picture>
</p>

## How it's built

### Arcessa Launcher

- **Code layout.** Shared launcher code lives in `app/src/main`: Kotlin in `data/`
  (apps, search, history, contacts, settings) and Compose screens in `ui/`.
- **Distribution flavors.** One `distribution` flavor dimension builds four variants:
  - `github`: includes an update check that reads this repository's latest release.
  - `play` and `fdroid`: no update code.
  - `demo`: a separate screenshot app with fictional data that installs beside Arcessa.
- **Release builds.** R8 shrinks, optimizes and obfuscates the code and drops unused
  resources. Git commit and repository data are left out of the APK, so builds from different
  checkouts come out byte for byte the same.
- **Testing and CI.** A GitHub Actions workflow runs unit tests, lint and a
  release build for the GitHub, Play and F-Droid flavors on every push and pull request.
- **Releases.** Releases are cut with the maintainer's `release.sh`, never by hand or from CI.
  One versionCode counter is shared across stores, and every release, beta or stable, takes
  the next number. Store metadata is kept in fastlane format.

### demiArch

- **Bootstrap.** `install.sh` is a short downloader: it fetches one pinned release tarball,
  checks it against the SHA-256 written in the script, and runs `core/install.sh`.
- **Layout.** `core/lib/` holds shared helpers (hardware, packages, desktop, state, wizard).
  `core/tools/` has one script per tool. `core/packages/` has one `.conf` module per
  optional package, and `core/desktops/` holds the `standard` and `tiling` profiles.
- **Base system.** One or more whole disks joined into a single btrfs volume with
  snapshot-ready subvolumes, a 1 GiB EFI system partition, zram swap and the Limine bootloader.
- **Hardware detection.** `core/lib/hardware.sh` reads `/sys` and `/proc` without root:
  chassis, CPU and microcode, every GPU, hybrid laptops, drives, memory and monitors.
- **Converge.** `demiarch converge` makes a machine match its toolbox. Files that already
  match are left alone, so a second run changes nothing; a file that differs is backed up
  before it is replaced.
- **Colors.** matugen takes colors from the wallpaper and writes them for Hyprland, Ghostty,
  Waybar, swaync, rofi and more.
- **Testing.** Separate test scripts cover hardware, the install plan, the bootstrap, the
  desktop, updates, the wizard, the AUR and the ISO, using synthetic example machines as
  fixtures. `check-hyprland-config.sh` asks Hyprland to verify each desktop's config, and
  `run-vm-install.sh` does an unattended install onto a blank virtual disk under QEMU.
- **ISO.** `iso/build.sh` builds the netinstall ISO from Arch's releng profile, and a GitHub
  Actions workflow builds the ISO.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="divider-dark.svg">
    <img src="divider-light.svg" alt="" width="100%">
  </picture>
</p>

## Tech stack

**Languages:** Kotlin, Shell, GDScript, Lua, JavaScript, Python
**Platforms and tools:** Android, Jetpack Compose, Gradle, Godot 4, Arch Linux, Hyprland,
btrfs, Limine, matugen, ZMK, GitHub Actions
**Licenses:** Arcessa Launcher is GPL-3.0. demiArch is 0BSD.

<p align="center">
  <a href="https://kotlinlang.org/"><picture><source media="(prefers-color-scheme: dark)" srcset="tech-stack/kotlin-dark.svg"><img src="tech-stack/kotlin-light.svg" alt="Kotlin" width="48" height="48"></picture></a>
  <a href="https://developer.android.com/studio"><img src="tech-stack/android-studio-light.svg" alt="Android Studio" width="48" height="48"></a>
  <a href="https://www.gnu.org/software/bash/"><picture><source media="(prefers-color-scheme: dark)" srcset="tech-stack/bash-dark.svg"><img src="tech-stack/bash-light.svg" alt="Bash" width="48" height="48"></picture></a>
  <a href="https://archlinux.org/"><picture><source media="(prefers-color-scheme: dark)" srcset="tech-stack/arch-linux-dark.svg"><img src="tech-stack/arch-linux-light.svg" alt="Arch Linux" width="48" height="48"></picture></a>
  <a href="https://www.kernel.org/"><img src="tech-stack/linux-light.svg" alt="Linux" width="48" height="48"></a>
  <a href="https://godotengine.org/"><picture><source media="(prefers-color-scheme: dark)" srcset="tech-stack/godot-dark.svg"><img src="tech-stack/godot-light.svg" alt="Godot" width="48" height="48"></picture></a>
  <a href="https://www.lua.org/"><img src="tech-stack/lua-light.svg" alt="Lua" width="48" height="48"></a>
  <a href="https://developer.mozilla.org/docs/Web/JavaScript"><img src="tech-stack/javascript-light.svg" alt="JavaScript" width="48" height="48"></a>
  <a href="https://github.com/features/actions"><picture><source media="(prefers-color-scheme: dark)" srcset="tech-stack/github-actions-dark.svg"><img src="tech-stack/github-actions-light.svg" alt="GitHub Actions" width="48" height="48"></picture></a>
  <a href="https://hypr.land/"><img src="tech-stack/hyprland-light.svg" alt="Hyprland" width="48" height="48"></a>
  <a href="https://developer.android.com/compose"><picture><source media="(prefers-color-scheme: dark)" srcset="tech-stack/jetpack-compose-dark.svg"><img src="tech-stack/jetpack-compose-light.svg" alt="Jetpack Compose" width="48" height="48"></picture></a>
  <a href="https://gradle.org/"><img src="tech-stack/gradle-light.svg" alt="Gradle" width="48" height="48"></a>
  <a href="https://www.python.org/"><picture><source media="(prefers-color-scheme: dark)" srcset="tech-stack/python-dark.svg"><img src="tech-stack/python-light.svg" alt="Python" width="48" height="48"></picture></a>
</p>

<p align="center"><sub>Limine, ZMK, btrfs, matugen</sub></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="divider-dark.svg">
    <img src="divider-light.svg" alt="" width="100%">
  </picture>
</p>

## Contact

Questions, feedback or collaboration: open an issue on the relevant repository, or email
[dev@berition.com](mailto:dev@berition.com).

[arcessa]: https://github.com/berition/arcessa-launcher
[demiarch]: https://github.com/berition/demiArch
[steam-launch-commander]: https://github.com/berition/steam-launch-commander

[arcessa-releases]: https://github.com/berition/arcessa-launcher/releases/latest
[arcessa-license]: https://github.com/berition/arcessa-launcher/blob/main/LICENSE
[arcessa-ci]: https://github.com/berition/arcessa-launcher/actions/workflows/build.yml
[arcessa-release-badge]: https://img.shields.io/github/v/release/berition/arcessa-launcher?style=flat-square&label=release&color=0969da
[arcessa-license-badge]: https://img.shields.io/github/license/berition/arcessa-launcher?style=flat-square&color=0969da
[arcessa-ci-badge]: https://img.shields.io/github/actions/workflow/status/berition/arcessa-launcher/build.yml?style=flat-square&label=build

[demiarch-releases]: https://github.com/berition/demiArch/releases/latest
[demiarch-license]: https://github.com/berition/demiArch/blob/main/LICENSE
[demiarch-iso]: https://github.com/berition/demiArch/actions/workflows/build-iso.yml
[demiarch-release-badge]: https://img.shields.io/github/v/release/berition/demiArch?sort=semver&style=flat-square&label=release&color=0969da
[demiarch-license-badge]: https://img.shields.io/github/license/berition/demiArch?style=flat-square&color=0969da
[demiarch-iso-badge]: https://img.shields.io/github/actions/workflow/status/berition/demiArch/build-iso.yml?branch=main&label=ISO%20build&style=flat-square
