<p align="center">
  <img src="avatar.png" alt="LinuxFruitSalad-HAZK pixel-art avatar" width="128" />
</p>

<h1 align="center">LinuxFruitSalad-HAZK</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=20&amp;duration=3200&amp;pause=900&amp;color=82FB9C&amp;center=true&amp;vCenter=true&amp;width=720&amp;lines=Building+animated+Omarchy+tools;QML+shaders%2C+pixel+art%2C+and+Linux;Freshly+tossed+open-source+projects" alt="Animated text: Building animated Omarchy tools; QML shaders, pixel art, and Linux; Freshly tossed open-source projects" />
</p>

<p align="center">
  <a href="https://github.com/linuxfruitsaladai"><img src="https://img.shields.io/badge/GitHub-linuxfruitsaladai-181717?logo=github" alt="GitHub: linuxfruitsaladai" /></a>
  <a href="https://omarchy.org/"><img src="https://img.shields.io/badge/Omarchy-4.5%20%2F%204.6%2B-82fb9c" alt="Built for Omarchy 4.5 and 4.6+" /></a>
  <a href="https://github.com/linuxfruitsaladai?tab=repositories"><img src="https://img.shields.io/badge/Projects-open%20source-7aa2f7" alt="Open-source projects" /></a>
</p>

## About

I’m a Linux tinkerer who likes interfaces that look like they escaped from a tiny arcade cabinet and behave like dependable system software. My playground is **Omarchy, Arch Linux, and Hyprland**: I build Quickshell interfaces, QML pixel shaders, lock screens, boot splashes, desktop themes, and tools that make GitHub feel at home on the desktop.

A recurring character in these projects is the **PixelField**: a living, Bayer-dithered scene that moves from desktop wallpaper to session lock screen to the encrypted boot prompt. It even gets a day job in a Git and GitHub HUD. The fun part is making the same visual idea work in very different places—from a normal desktop to the tiny, early-boot world before Linux has fully arrived.

I care about the unglamorous bits too: small rendering budgets, sleeping when idle, respecting the host system, and making updates boring. The ideal result is a little bit magical on screen and pleasantly uneventful under the hood.

## Stack & style

`Arch Linux` · `Omarchy` · `Hyprland` · `Quickshell` · `Qt Quick / QML` · `JavaScript` · `Python` · `Bayer dithering` · `AI-assisted workflows`

**Visual signature:** pixel fields, etched wordmarks, green-on-black neon, live theme sync, and motion that knows when to take a nap.

## The project map

Think of the repos as one small Linux fruit bowl, with the PixelField wandering between rooms:

| Where the pixels are | Project | What it does |
| --- | --- | --- |
| On the desktop | [OMX-Base-theme](https://github.com/linuxfruitsaladai/OMX-Base-theme) | OLED-black Omarchy theme and animated wallpaper |
| Session locked | [OMX-LockScreen-LFS](https://github.com/linuxfruitsaladai/OMX-LockScreen-LFS) | Animated Wayland lock screen with password, fingerprint, and optional face unlock |
| Before the login prompt | [OMX-Lukspage](https://github.com/linuxfruitsaladai/OMX-Lukspage) | Pixel-art LUKS unlock screen for the initramfs |
| Between the commits | [OMX-GitHUD-LFS](https://github.com/linuxfruitsaladai/OMX-GitHUD-LFS) | GitHub queues, CI, traffic, and local Git/LFS in an Omarchy HUD |

## The house recipe

- **Keep the pixels tiny.** Draw low-resolution Canvas grids and scale them cleanly; spend the saved budget on good motion, not a giant rendering loop.
- **Let motion rest.** Pause when a panel closes, a screen blanks, or reduced motion is requested. The desktop can have its quiet back.
- **Play nicely with Linux.** Integrate through Omarchy’s plugin surfaces, keep system files stock, and make upgrades less of a jump scare.
- **Make the details smile.** Etched wordmarks, theme-aware colors, pointer ripples, and the occasional pixel shockwave make the tools feel like they belong to a person.

## Featured work

The demos below are animated GIFs and render directly in GitHub Markdown. Each project links to its repository for source, installation, and full documentation.

---

### 🧪 What's in the Bowl (`cat ~/.config/salad.toml`)

```toml
[ingredients]
base      = "Omarchy + Hyprland + Initramfs Sway"
crunch    = "Quickshell + QML Canvas + 8x8 Bayer dithering"
dressing  = "Hackerman #82FB9C (zero-calorie GPU footprint)"
secret    = "AI agents + late-night vibes"

[status]
diet      = "100% green GitHub squares (digital lettuce)"
motto     = "If it doesn't animate at 40 FPS on 100 KB of Canvas, chop harder."
```

---

### 🔐 Featured Mix 1: [OMX-LockScreen-LFS](https://github.com/linuxfruitsaladai/OMX-LockScreen-LFS)

A Wayland session lock screen for **Omarchy** that steals the animated Bayer-dithered pixel field and etched `OMARCHY` wordmark vibe from [omarchy.org](https://omarchy.org/), runs on a `1px`-per-cell Canvas diet, and plays nice with password, fingerprint, and Omafaze face unlock.

<p align="center">
  <a href="https://github.com/linuxfruitsaladai/OMX-LockScreen-LFS">
    <img src="https://raw.githubusercontent.com/linuxfruitsaladai/OMX-LockScreen-LFS/main/assets/lockscreen-banner.png" alt="OMX-LockScreen-LFS pixel-art banner" width="780" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/linuxfruitsaladai/OMX-LockScreen-LFS">
    <img src="https://raw.githubusercontent.com/linuxfruitsaladai/OMX-LockScreen-LFS/main/assets/demo-etch-reveal.gif" alt="OMX-LockScreen-LFS lock-in reveal and wordmark etch" width="780" />
  </a>
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/linuxfruitsaladai/OMX-LockScreen-LFS">
        <img src="https://raw.githubusercontent.com/linuxfruitsaladai/OMX-LockScreen-LFS/main/assets/demo-interactive.gif" alt="Interactive pointer glow, typing ripples, and shockwave" width="100%" />
      </a>
      <br />
      <sub><b>Interactive Glow, Typing Pulses &amp; Shockwaves</b></sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/linuxfruitsaladai/OMX-LockScreen-LFS">
        <img src="https://raw.githubusercontent.com/linuxfruitsaladai/OMX-LockScreen-LFS/main/assets/demo-themes.gif" alt="Live Omarchy theme palette synchronization" width="100%" />
      </a>
      <br />
      <sub><b>Live Sync Across 22+ Omarchy Themes</b></sub>
    </td>
  </tr>
</table>

```sh
omarchy plugin add https://github.com/linuxfruitsaladai/OMX-LockScreen-LFS.git --enable
omarchy restart shell
```

---

### 🥾 Featured Mix 2: [OMX-Lukspage](https://github.com/linuxfruitsaladai/OMX-Lukspage)

The same Bayer-dithered pixel field and etched `OMARCHY` wordmark from `OMX-LockScreen-LFS`, ported into the initramfs (`omarchy-splash`) for your **LUKS disk-unlock boot prompt** — running under Sway (`pixman`) + Quickshell (`software` backend) with live ESP theme sync and update-safe `mkinitcpio` overlay hooks.

<p align="center">
  <a href="https://github.com/linuxfruitsaladai/OMX-Lukspage">
    <img src="https://raw.githubusercontent.com/linuxfruitsaladai/OMX-Lukspage/main/assets/lukspage-banner.png" alt="OMX-Lukspage pixel-art banner" width="780" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/linuxfruitsaladai/OMX-Lukspage">
    <img src="https://raw.githubusercontent.com/linuxfruitsaladai/OMX-Lukspage/main/assets/demo-etch-reveal.gif" alt="OMX-Lukspage boot-in reveal and wordmark etch" width="780" />
  </a>
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/linuxfruitsaladai/OMX-Lukspage">
        <img src="https://raw.githubusercontent.com/linuxfruitsaladai/OMX-Lukspage/main/assets/demo-interactive.gif" alt="Pointer glow, typing ripples, password reveal, progress bar, and wrong-password shockwave" width="100%" />
      </a>
      <br />
      <sub><b>Pointer Glow, Typing Pulses, Reveal &amp; Shockwaves</b></sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/linuxfruitsaladai/OMX-Lukspage">
        <img src="https://raw.githubusercontent.com/linuxfruitsaladai/OMX-Lukspage/main/assets/demo-themes.gif" alt="Live Omarchy theme palette synchronization from ESP credentials" width="100%" />
      </a>
      <br />
      <sub><b>Live Sync Across 22+ Omarchy Themes</b></sub>
    </td>
  </tr>
</table>

```sh
omarchy plugin add https://github.com/linuxfruitsaladai/OMX-Lukspage.git --enable
stage_dl="$(mktemp -d)"
gh release download v1.0.3 -R linuxfruitsaladai/OMX-Lukspage -p omx-lukspage-v1.0.3.tar.gz -D "$stage_dl"
stage_root="$(sudo mktemp -d /run/omx-lukspage-stage.XXXXXX)"
sudo install -m 0600 -o root -g root "$stage_dl/omx-lukspage-v1.0.3.tar.gz" "$stage_root/omx-lukspage-v1.0.3.tar.gz"
rm -rf "$stage_dl"
printf '%s  %s\n' '7a534fd60a679a2ed02884be13115772c9a5fe671728e9cb23fd5966fab7860e' "$stage_root/omx-lukspage-v1.0.3.tar.gz" | sudo sha256sum -c -
sudo tar --no-same-owner -xzf "$stage_root/omx-lukspage-v1.0.3.tar.gz" -C "$stage_root"
sudo "$stage_root/install.sh" --trust-sums-sha256 072b18acf8cd16c741f8de87e285387ecf3bc454c3990e5c914557ab755cf35d
sudo rm -rf "$stage_root"
```

---

### ⚡ Featured Mix 3: [OMX-GitHUD-LFS](https://github.com/linuxfruitsaladai/OMX-GitHUD-LFS)

Your entire Git & GitHub universe in one living, auto-expanding Bayer-dithered Omarchy HUD — unifying GitHub Queues & Inbox, conditional-ETag Actions CI, 14-day Traffic heatmaps, and Local Git + LFS repo management inside `omarchy-shell`.

<p align="center">
  <a href="https://github.com/linuxfruitsaladai/OMX-GitHUD-LFS">
    <img src="https://raw.githubusercontent.com/linuxfruitsaladai/OMX-GitHUD-LFS/main/assets/githud-banner.png" alt="OMX-GitHUD-LFS pixel-art banner" width="780" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/linuxfruitsaladai/OMX-GitHUD-LFS">
    <img src="https://raw.githubusercontent.com/linuxfruitsaladai/OMX-GitHUD-LFS/main/assets/demo-overview-heatmap.gif" alt="OMX-GitHUD-LFS Bayer PixelField and animated 53-week heatmap" width="780" />
  </a>
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/linuxfruitsaladai/OMX-GitHUD-LFS">
        <img src="https://raw.githubusercontent.com/linuxfruitsaladai/OMX-GitHUD-LFS/main/assets/demo-expand-tabs.gif" alt="Auto-expanding tabs across Actions CI, Traffic, and Local Git" width="100%" />
      </a>
      <br />
      <sub><b>Auto-Expanding Tabs: Actions CI, Traffic &amp; Local Git</b></sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/linuxfruitsaladai/OMX-GitHUD-LFS">
        <img src="https://raw.githubusercontent.com/linuxfruitsaladai/OMX-GitHUD-LFS/main/assets/demo-themes.gif" alt="Live Omarchy theme palette synchronization" width="100%" />
      </a>
      <br />
      <sub><b>Live Sync Across 22+ Omarchy Themes</b></sub>
    </td>
  </tr>
</table>

```sh
omarchy plugin add https://github.com/linuxfruitsaladai/OMX-GitHUD-LFS.git --enable
```

---

### 🎨 Featured Mix 4: [OMX-Base-theme](https://github.com/linuxfruitsaladai/OMX-Base-theme)

A true-black OLED Omarchy theme and background plugin with vivid TokyoLED accents and a lightweight animated PixelField wallpaper. The same project can be installed as a theme or a shell plugin.

<p align="center">
  <a href="https://github.com/linuxfruitsaladai/OMX-Base-theme">
    <img src="https://raw.githubusercontent.com/linuxfruitsaladai/OMX-Base-theme/main/assets/demo-pixelfield-desktop.gif" alt="OMX-Base-theme animated PixelField wallpaper, wordmark etch, and ambient orbs" width="780" />
  </a>
</p>

```sh
omarchy plugin add https://github.com/linuxfruitsaladai/OMX-Base-theme.git --enable
```

---

## Find me

- [GitHub profile](https://github.com/linuxfruitsaladai)
- [All repositories](https://github.com/linuxfruitsaladai?tab=repositories)

---

<p align="center">
  <sub>Freshly tossed by <strong>LinuxFruitSalad-HAZK</strong> · Built on Omarchy 🐧🥗</sub>
</p>
