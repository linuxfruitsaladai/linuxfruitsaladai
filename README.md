<p align="center">
  <img src="avatar.png" alt="LinuxFruitSalad-HAZK pixel-art avatar" width="128" />
</p>

```text
  _     _                  _____           _ _   ____        _           _
 | |   (_)_ __  _   ___  _|  ___| __ _   _(_) |_/ ___|  __ _| | __ _  __| |
 | |   | | '_ \| | | \ \/ / |_ | '__| | | | | __\___ \ / _` | |/ _` |/ _` |
 | |___| | | | | |_| |>  <|  _|| |  | |_| | | |_ ___) | (_| | | (_| | (_| |
 |_____|_|_| |_|\__,_/_/\_\_|  |_|   \__,_|_|\__|____/ \__,_|_|\__,_|\__,_|
                                                         [ HAZK // ARCH LAB ]
```

### 🥗 Just a fruit salad-er making things combine.

Tossing **Arch Linux**, **Hyprland**, **Quickshell**, **QML shaders**, and **AI agents** into the same bowl until something unnecessarily cool compiles.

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

<p align="center">
  <sub>Freshly tossed by <strong>LinuxFruitSalad-HAZK</strong> · Built on Omarchy 🐧🥗</sub>
</p>
