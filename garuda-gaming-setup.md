# Garuda Dragonized — Lean Gaming Setup

> **Goal:** Install the Dragonized (KDE) base edition, then manually layer in the
> CachyOS kernel, Steam, and a gaming performance stack — without the bloat of
> the Gaming edition.

---

## 1. Choose the Right ISO

Download **Garuda KDE Dr460nized** (not the Gaming edition) from
[garudalinux.org](https://garudalinux.org/downloads).

You get the full Dragonized aesthetic and Garuda tooling, minus the pre-installed
launcher zoo and game clients.

---

## 2. Install Normally

Run the **Calamares** installer as usual. Garuda sets up **btrfs + snapper** by
default, giving you automatic snapshots before system updates — a useful safety
net.

---

## 3. CachyOS Kernel

Garuda ships with **Chaotic-AUR** pre-enabled, so the CachyOS kernel is available
immediately after install.

```bash
sudo pacman -S linux-cachyos linux-cachyos-headers
```

Regenerate the bootloader config:

```bash
sudo update-grub
```

Reboot and select `linux-cachyos` in GRUB. To make it the default, use the
**Garuda Boot Options** GUI or edit `/etc/default/grub` directly.

> **Why CachyOS?** It ships with the BORE scheduler, MGLRU memory management,
> and a collection of latency/throughput patches that make a real difference for
> gaming workloads.

---

## 4. Performance Tweaks

### 4.1 Garuda's Built-in Layer

These are installed by default and should stay:

```bash
# Verify presence
pacman -Q ananicy-cpp irqbalance garuda-system-maintenance
```

Enable if not already running:

```bash
sudo systemctl enable --now ananicy-cpp irqbalance
```

`ananicy-cpp` applies community-maintained process priority rules automatically —
games, audio daemons, and compositors all get appropriate nice/ionice values
without any manual configuration.

---

### 4.2 Gaming Packages

```bash
sudo pacman -S steam gamemode lib32-gamemode mangohud lib32-mangohud gamescope
```

| Package | Purpose |
|---|---|
| `steam` | Game client |
| `gamemode` + `lib32-gamemode` | CPU governor boost + process tweaks on launch |
| `mangohud` + `lib32-mangohud` | In-game overlay (FPS, temps, VRAM, frametimes) |
| `gamescope` | Wayland micro-compositor for FPS caps, scaling, VRR |

Add your user to the `gamemode` group:

```bash
sudo usermod -aG gamemode $USER
```

Log out and back in for the group change to take effect.

---

### 4.3 CPU Governor

Garuda defaults to `schedutil`. Set it to `performance` for gaming:

**One-shot (current session):**

```bash
sudo cpupower frequency-set -g performance
```

**Permanent via udev rule:**

```bash
echo 'SUBSYSTEM=="cpu", ACTION=="add", ATTR{cpufreq/scaling_governor}="performance"' \
  | sudo tee /etc/udev/rules.d/50-cpu-governor.rules
```

---

### 4.4 Kernel Parameters

Edit `/etc/default/grub` and append to `GRUB_CMDLINE_LINUX_DEFAULT`:

```
mitigations=off nowatchdog split_lock_detect=off
```

| Parameter | Effect |
|---|---|
| `mitigations=off` | Removes Spectre/Meltdown overhead. Tradeoff: performance vs. security — common choice on single-user gaming rigs |
| `nowatchdog` | Disables the NMI watchdog, reduces latency spikes |
| `split_lock_detect=off` | Avoids stalls in some games and Wine workloads |

Apply:

```bash
sudo update-grub
```

---

### 4.5 Sysctl Tweaks

Create `/etc/sysctl.d/99-gaming.conf`:

```ini
# Reduce swappiness (Garuda already defaults to 10 with zram)
vm.swappiness = 10

# Larger dirty page window for smoother I/O during gaming
vm.dirty_ratio = 10
vm.dirty_background_ratio = 5

# Network throughput
net.core.netdev_max_backlog = 16384
```

Apply immediately:

```bash
sudo sysctl --system
```

---

## 5. Steam Launch Options

Per-game in Steam → Properties → Launch Options:

**Gamemode only:**
```
gamemoderun %command%
```

**Gamemode + MangoHud overlay:**
```
gamemoderun mangohud %command%
```

**Gamescope (Wayland, optional):**
```
gamescope -f -r 165 -- gamemoderun %command%
```
> Replace `165` with your monitor's refresh rate.

---

## 6. Optional: Proton

For non-native games, use **Proton-GE** for broader compatibility:

```bash
# Install ProtonPlus (GUI manager) from Chaotic-AUR
sudo pacman -S protonplus
```

Or manually drop releases from
[github.com/GloriousEggroll/proton-ge-custom](https://github.com/GloriousEggroll/proton-ge-custom)
into `~/.steam/root/compatibilitytools.d/`.

---

## 7. What to Skip / Remove

If anything unwanted crept in:

```bash
sudo pacman -Rns heroic-games-launcher lutris bottles \
  garuda-gaming-meta playonlinux
```

Keep `wine` and `winetricks` only if you need non-Steam Windows games.

---

## Summary

| Layer | Solution |
|---|---|
| **Kernel** | `linux-cachyos` via Chaotic-AUR |
| **Process priority** | `ananicy-cpp` (Garuda default) |
| **IRQ balancing** | `irqbalance` (Garuda default) |
| **CPU governor** | `performance` via udev rule |
| **Game booster** | `gamemode` + `gamemoderun` launch flag |
| **Overlay** | `mangohud` |
| **Compositor** | `gamescope` (optional, Wayland) |
| **Kernel params** | `mitigations=off nowatchdog split_lock_detect=off` |
| **Sysctl** | `/etc/sysctl.d/99-gaming.conf` |
| **Proton** | Proton-GE via ProtonPlus |

This gets you 95% of what the Gaming edition delivers, without the pre-installed
clients and extra packages you'll never use.
