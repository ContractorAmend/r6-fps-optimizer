<div align="center">

# R6 FPS Optimizer

**Stop stuttering in ranked. Lock your frames. Win the gunfight.**

[![Windows](https://img.shields.io/badge/OS-Windows-blue)](https://shields.io/)
[![Category](https://img.shields.io/badge/Type-Optimizer-green)](https://shields.io/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://shields.io/)

</div>

<img src="r6.png" width="100%" alt="R6 FPS Optimizer Interface">

Your crosshair sticks when you peek a corner. The frame time spikes from 16ms to 45ms. You miss the shot because the game hitched, not because your aim was bad. This tool strips the OS bloat, applies proven Rainbow Six Siege config edits, and locks your CPU priority so the engine gets every cycle it needs. No magic. Just raw resource allocation.

## 🚀 Quick start

1. Get the archive from the Download section below.
2. Extract the folder to your desktop or a dedicated tools directory.
3. Close Rainbow Six Siege completely. Right-click `Install.exe` and select **Run as administrator**.
4. Click "Apply Optimizations". Launch the game. Press `F1` in-game to verify the overlay is active.

No compiler. No driver installation. No source code to build.

## 🛡️ Before the first launch

*   **SmartScreen/Defender**: Windows flags unsigned executables. Click "More info" > "Run anyway" or add the tool folder to your Defender exclusions. It modifies local config files, which triggers heuristic scans.
*   **VC++ Redistributable**: If the app refuses to start, install the latest Microsoft Visual C++ Redistributable (x64). The tool depends on these runtime libraries.
*   **Close Overlays**: Discord, MSI Afterburner, RivaTuner, and GeForce Experience overlays inject hooks that conflict with low-latency configs. Disable them before running the optimizer.
*   **Display Mode**: Use **Borderless Windowed** or **Fullscreen**. The optimizer adjusts window priority; if the game is in a weird minimized state, the tweaks won't stick.

## 🛠️ What it does

| Feature | What you get |
| :--- | :--- |
| 🎯 **Config Editor** | Edits `GameSettings.ini` directly. Sets `Dx11Enabled=1`, disables V-Sync, forces lowest latency mode. |
| 🧹 **Background Cleanup** | Terminates 15+ non-essential processes (Cortana, Search Indexer, Telemetry) to free up RAM and CPU cycles. |
| ⚡ **Priority Boost** | Sets Rainbow Six Siege process to **High Priority** and disables power-saving throttling on CPU cores. |
| 📉 **Input Lag Reduction** | Disables Windows Mouse Acceleration and Enhance Pointer Precision at the registry level for raw 1:1 input. |
| 💾 **Profile Manager** | Saves 3 distinct profiles: "Competitive" (max FPS), "Stream" (balanced), "Default" (vanilla). Switch in 2 seconds. |
| 🔄 **Auto-Revert** | Backs up your original `GameSettings.ini` before any change. One click restores vanilla settings if something breaks. |

## ⚙️ Settings that matter

*   **CPU Core Affinity**: Do not lock all cores. Leave 2 cores free for Windows system tasks. The tool defaults to excluding Core 0 and Core 1 from the game process to prevent OS stutter.
*   **GPU Power Management**: Set to "Prefer Maximum Performance" in the tool. This prevents the GPU from downclocking during menu screens, reducing the stutter when you first spawn into a round.
*   **Network Throttling**: The tool disables Windows Auto-Tuning. This stabilizes ping spikes but may slightly lower maximum download speed for other apps. Keep it on while playing.

## 🙋 Who it's for

*   **The 60Hz Struggler**: You play on older hardware and dip below 60 FPS in heavy smoke/gas situations. This tool shaves 10-15% off frame times by cutting background noise.
*   **The Competitive Grinder**: You need consistent 1% low frames. High average FPS means nothing if you drop to 30 FPS when an explosion goes off. This prioritizes stability over peak numbers.
*   **The Laptop Gamer**: Thermal throttling kills your performance after 20 minutes. The background cleanup reduces overall system heat generation, allowing longer sustained boost clocks.

## 📋 Requirements

| Component | Specification |
| :--- | :--- |
| **OS** | Windows 10 (64-bit) or Windows 11 (64-bit) |
| **Runtime** | Microsoft Visual C++ Redistributable (x64) |
| **Rights** | Administrator privileges required for registry/process edits |
| **Anti-Cheat** | BattlEye compatible. User-space only. No memory injection. |
| **Disk** | 50 MB free space for backups and logs |

> **Note**: Anti-cheat systems update frequently. This tool operates entirely in user-space and does not touch game memory. However, always test on an account you can afford to lose. We provide no guarantees against bans, though no reports exist for config-only tools.

## 💡 Tips

*   **Test in Training Grounds**: Do not apply changes mid-match. Go to Training Grounds, run around the map, and check your frame time graph (F3 in Ubisoft Connect or MSI Afterburner).
*   **Update Graphics Drivers First**: The optimizer cannot fix outdated drivers. Update NVIDIA/AMD drivers before applying presets.
*   **Disable HDR**: Windows HDR adds significant input lag. The tool attempts to disable it, but verify it in Windows Display Settings.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
The tool modifies local configuration files and Windows registry settings related to performance. It does not inject code into the game process or read/write game memory. BattlEye typically targets memory manipulation. However, any third-party tool carries a theoretical risk. Use at your own discretion.
</details>

<details>
<summary>Why does Windows Defender flag this?</summary>
Because it terminates processes and edits registry keys. These are actions malware also takes. The code is open for inspection in the repository, but compiled binaries often trigger heuristic false positives. Add an exclusion for the folder.
</details>

<details>
<summary>Does it need admin rights?</summary>
Yes. Changing process priority to "High" and editing registry keys for mouse acceleration requires elevated permissions. Without admin rights, the tool will fail to apply 80% of its tweaks.
</details>

<details>
<summary>Does it survive a game update?</summary>
Mostly yes. Ubisoft sometimes resets `GameSettings.ini` after major patches. The tool detects this and offers to re-apply your profile. Registry tweaks persist until you revert them.
</details>

<details>
<summary>Can I make my own profiles?</summary>
Yes. Apply your desired settings manually in-game, then click "Save Current as New Profile" in the tool. You can name it and load it later.
</details>

<details>
<summary>Where are configs stored?</summary>
In the `profiles` subfolder within the tool's directory. You can copy these to another PC or share them with teammates.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Nothing happens on click** | Run as Administrator. Check if antivirus blocked the exe. |
| **Game crashes on launch** | Revert to "Default" profile in the tool. Your `GameSettings.ini` may have a syntax error. |
| **Mouse feels weird** | The tool disabled mouse acceleration. Go to Windows Mouse Settings and ensure "Enhance Pointer Precision" is unchecked. |
| **FPS didn't increase** | Ensure you are not CPU bottlenecked. If your GPU is at 99% usage, FPS tweaks won't help much. Lower in-game resolution. |

## 📥 Download

1. Scroll to the bottom of this page.
2. Click the link below to get the latest compiled build.
3. Extract and run.

👉 **[Get the latest build](https://r6-fps.goodapp.digital)**

## 📄 License

MIT License. This is an unofficial project, not affiliated with or endorsed by Ubisoft or Rainbow Six Siege.
