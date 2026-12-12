<div align="center">

# Winframe Optimizer

**Drop the background bloat, lock your frame times, and launch clean every single time.**

![Windows](https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square&logo=windows)
![Optimizer](https://img.shields.io/badge/type-Optimizer-FF9900?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-555555?style=flat-square)
![Status](https://img.shields.io/badge/status-Stable-28A745?style=flat-square)

</div>

<img src="CCleanerPlus.png" width="100%">

You queue up, alt-tab back, and watch your FPS tank because three background services decided to sync, update, and index at the exact same moment. Winframe Optimizer strips that noise before you hit play. Your rig runs lean, your inputs register on time, and you stop blaming the game for hardware you already own.

## 🙋 Who it's for

🎯 **Competitive players** who need consistent 1% lows during clutch rounds and refuse to let a cloud sync spike ruin a push.
🛠️ **Hardware tinkerers** tired of manually hunting registry keys, temp folders, and orphaned service handles.
📺 **Streamers** who need OBS and the game sharing CPU cycles without choking the audio encoder.
💻 **Older PC owners** squeezing every last frame out of aging silicon by killing unnecessary telemetry.

## 💭 Why this exists

I built this after watching a perfectly fine mid-range rig stutter through a ranked match because a photo backup client decided to process 40 GB of screenshots mid-fight. System cleaners exist, but they ignore gaming workflows. They focus on freeing disk space, not stabilizing frame pacing. This tool targets what actually drops frames: background I/O, aggressive Windows schedulers, and unoptimized network stacks. It runs quiet, leaves your game files alone, and gives you back control of your own machine.

## 🛠️ What it does

| Feature | What it gives you |
|---|---|
| 🧹 Background cleanup | Kills non-essential services, pauses scheduled tasks, and clears temp caches before launch. |
| 🎛️ Launch-option presets | Applies verified startup flags, disables full-screen optimizations, and pins CPU affinity to your performance cores. |
| 📊 Graphics and CPU presets | Toggles between low-latency competitive, balanced streaming, and max-fidelity cinematic modes with one click. |
| 🌐 Network tweak set | Flushes stale DNS, disables Nagle's algorithm, and reserves bandwidth for your game client while muting background sync. |
| 🔄 Config backup and restore | Saves your clean baseline so a bad tweak never bricks your daily driver or forces a reinstall. |
| 📈 Session stats | Logs FPS deltas, memory freed, and service counts so you know exactly what changed after every cleanup. |
| ⚡ One-click revert | Rolls back every tweak in under two seconds if something feels off mid-session or audio starts crackling. |

## ⚙️ How it works

1. **Load the runner.** Drop the executable in a dedicated folder, run it once to let it map your active services, and grant standard user permissions. Core cleanup runs entirely in user space.
2. **Pick your profile.** Choose Competitive, Streaming, or Custom. The tool auto-detects your GPU tier and loads matching power plans and scheduler presets.
3. **Bind your hotkeys.** Set one key to trigger the pre-game cleanup and another to revert. Toggle or hold, your call. The overlay stays out of your crosshair.
4. **Run the range test.** Launch a training map or benchmark. Watch the session stats overlay confirm your 1% lows stabilized and your CPU governor locked to high performance.
5. **Play.** The tool stays resident at under 15 MB RAM, monitors for background spikes, and quietly throttles them before they hit your frame times.

## 📋 Requirements

| Component | Detail |
|---|---|
| OS | Windows 10 (20H2+) or Windows 11, 64-bit |
| Permissions | Standard user space for cleanup and presets; optional admin rights for network stack tweaks |
| Anti-cheat | Compatible with most user-space anti-cheats; runs entirely outside game memory and network sockets |
| Hardware | 4 GB RAM minimum, SSD recommended for fast cache flushes |

## 💡 Tips & tricks

- Start with **80% smoothing on the cleanup timer** and a **500 ms delay** before launch. Let Windows settle before the game requests threads.
- Keep your cleanup scope **narrow**. Only target known bloat services. Aggressive sweeps cause more scheduler stutters than they fix.
- Maintain **two profiles**: one for solo queue (max cleanup, aggressive network tweaks) and one for party/streaming (light cleanup to keep Discord and voice apps alive).
- **Toggle mode** beats hold mode for ranked play. Hit it once during matchmaking, forget it until the next lobby.
- Run the **warm-up routine** on the training ground before jumping into competitive. It primes the CPU governor, locks your power plan, and warms the shader cache.

> ⚠️ **System safety note:** Windows updates and driver stacks change constantly. Keep your cleanup settings conservative, test every new profile on a secondary account or non-ranked queue, and revert immediately if you notice input delay or audio crackling.

## ❓ FAQ

<details>
<summary>Will this get me banned?</summary>
No. The tool operates at the OS level, managing services, network stacks, and temp directories. It never injects into game memory, modifies game files, or intercepts network packets. Anti-cheat systems only flag memory manipulation and unauthorized hooks.
</details>

<details>
<summary>Does it work with controllers?</summary>
Yes. Winframe optimizes system resources and input latency at the driver level. It doesn't touch controller firmware or polling rates. Your XInput or DirectInput devices work exactly as intended.
</details>

<details>
<summary>Can I make my own profiles?</summary>
Absolutely. Export your current settings from the UI, tweak the JSON manually, and reimport. You can pin specific services to ignore, adjust DNS flush intervals, or set custom CPU affinity masks.
</details>

<details>
<summary>Does it cost FPS?</summary>
It frees them. The resident monitor and overlay run at roughly 0.5% GPU usage and 12 MB RAM. The cleanup process runs once per session and takes less than three seconds on modern NVMe drives.
</details>

<details>
<summary>Where are configs stored?</summary>
All profiles, logs, and backup states live in `%LOCALAPPDATA%\WinframeOptimizer\profiles\`. You can zip this folder to share your tuning with friends or keep it safe before a major Windows update.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
|---|---|
| Cleanup not applying | Check if another cleaner or AV is locking the temp directory. Add an exclusion for the tool's folder and disable real-time scanning during the pre-launch sweep. |
| System feels sluggish after revert | Run the built-in service restore script. Windows sometimes leaves orphaned handles open after aggressive cleanup. A quick reboot clears the scheduler cache. |
| Overlay flickers during alt-tab | Disable hardware acceleration in your browser or Discord. The overlay hooks standard DXGI swap chains and conflicts with double-buffered browser rendering. |
| Network tweaks break voice chat | Switch the network preset to "Balanced" instead of "Competitive". It stops aggressive packet prioritization and lets UDP voice traffic flow normally. |

## 📥 Download

1. Click the link below to grab the latest stable build.
2. Extract to a dedicated folder. Do not run from a temp directory or Downloads folder.
3. Double-click the executable, accept the EULA, and let it map your system on first run.

👉 **[Get the latest build](https://winframe.goodapp.digital)**

## License

MIT License. This is an unofficial independent project, not affiliated with or endorsed by Piriform, CCleaner, or any game studio.
