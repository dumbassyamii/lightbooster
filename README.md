# LightBooster

LightBooster is a free Windows 11 tool for tuning game performance and measuring latency. Compare **FPS, frame time and ping** before and after changing a setting to see what works on your PC. Search **66 settings and tools** or edit game settings for **Fortnite, Roblox and Apex Legends**.

**[Download the latest LightBooster for Windows 11 x64](https://github.com/dumbassyamii/lightbooster/releases/latest/download/LightBooster_installer.exe)** · [What's new](https://github.com/dumbassyamii/lightbooster/releases/latest) · [All releases](https://github.com/dumbassyamii/lightbooster/releases)

> **Background RAM (window hidden)** · The **0.1–0.2 MB** figure applies only when LightBooster is idle in the system tray. We measured the app’s [private working set](https://learn.microsoft.com/en-us/windows/win32/procthread/process-working-set) on one PC over 65 seconds (240 samples, rounded to one decimal place). Opening the window, scanning games or downloading updates can increase RAM use.

Run `LightBooster_installer.exe` as administrator. Setup downloads the .NET 8 Desktop Runtime x64 if missing. [Microsoft lists November 10, 2026 as the end of support for .NET 8](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core).

<details>
<summary><strong>Run your first benchmark</strong> · compare one change in the same game</summary>

1. Back up your files and use **Restore Point**. Take your first measurement before running **Scan Games** or **Auto Tweaks**. Both can enable **Auto Boost**.
2. Start a game. Open **Benchmark**, click **Refresh** and select the game window. Choose a ping target and a duration of 15, 30 or 60 seconds.
3. Click **Record Before**. Switch back to the game within five seconds. Keep LightBooster open behind it. Minimizing LightBooster cancels the recording.
4. Change one setting, such as **Game Mode**. Click **Record After** and repeat the same scene with the same graphics settings, duration and ping target.

| Metric | How to read it |
| --- | --- |
| Average FPS | Higher means the game submitted more frames per second. Frame capture supports DXGI and Direct3D 9. |
| Frame time | Lower means less time between frames. If the **P99** is 18 ms, at least 99% of measured intervals lasted 18 ms or less. Check this value for stutters even when average FPS is high. |
| Median ping | Lower means a shorter round trip to the chosen IP. The default is `1.1.1.1`. For game-specific results, use a game server IP that answers ping requests. Gaps indicate missing replies. |

Select a chart to compare both runs second by second. **Retest After** keeps the original baseline. The latest pair stays on your PC.

</details>

## Settings and tools

Press **Ctrl+K** or **Ctrl+F** to search in English or Hungarian. Use **Ctrl+Tab** to change categories and **Enter** to jump to a control. You decide whether to apply it.

| Search area | Entries | What you can do |
| --- | ---: | --- |
| Tweaks | 5 | Set timer resolution, start with Windows, create a restore point, run Auto Tweaks or reset tweaks. |
| General | 10 | Adjust mouse acceleration, the Sticky Keys prompt, transparency, startup delay and the global shortcut. Clean disks, check drive health, create a system report or export and import settings. |
| Performance | 33 | Tune scheduling, memory, power, graphics and networking. Choose a preset or change individual settings. |
| System | 14 | Manage startup apps, Windows Update, Copilot, Explorer, hibernation, Fast Startup, Sticky Keys and Edge. Test or restore DNS settings and move user folders. |
| Extra Apps | 2 | Save installers or install any of 26 apps. Office has seven separate installation choices. |
| CRU | 1 | **Custom Resolutions** adds display modes per monitor. Applying changes can restart the graphics driver. |
| NVIDIA | 1 | **NVIDIA Driver Clean Install** opens NVCleanstall. If it’s missing, LightBooster downloads it from TechPowerUp and checks its SHA-256, publisher and product name before opening it. |
| **Total** | **66** | 40 individual switches, 3 presets, 4 GPU entries, 1 Priority Split selector and 18 tools or actions. |

The 66 entries count search results. The game editors and Playbook Builder have their own controls, listed below.

### Game detection and priority

- **Scan Games** checks installed games from Steam, Epic, Riot, Ubisoft and other launchers. A manual scan enables **Auto Boost** for every game it finds. The startup scan leaves your selections alone.
- Under **Tweaks**, turn on **Auto Boost** for a game or running app. LightBooster requests high CPU priority, sets memory priority and asks Windows to prefer the high-performance GPU for that executable. The separate **FSO** switch disables Windows fullscreen optimizations for it.
- **Game Session Mode** can enable Game Mode and Ultimate Plan, pause automatic Windows updates and mute notifications. It restores the settings it changed when the last watched game exits.

Closing the window keeps LightBooster in the system tray. Animations stop when the window loses focus. Use the tray menu to quit.

<details>
<summary><strong>Tweaks, General and System</strong> · 29 entries</summary>

#### Tweaks · 5

- **Timer Res** requests a 0.5 ms Windows timer resolution while enabled.
- **Startup** launches LightBooster when you sign in.
- **Restore Point** asks Windows to create a system restore point.
- **Auto Tweaks** chooses a profile based on installed RAM and applies a batch of changes. See the warning below.
- **Reset All Tweaks** resets managed tweaks, clears the boost list and releases the timer request.

#### General · 10

- **Disable Mouse Acceleration** makes Windows pointer movement independent of how fast you move the mouse.
- **Disable Sticky Keys Popup** suppresses the prompt triggered by pressing Shift five times.
- **Disable Transparency** turns off Windows transparency effects.
- **Remove Startup Delay** lets startup apps launch sooner after sign-in.
- **Global Hotkey** brings the window back. Enable it to use **Ctrl+Alt+B** or record another shortcut.
- **Disk Cleanup** covers five categories. Choose temporary files, Windows Update cache, DirectX shader cache, NVIDIA shader cache or the Recycle Bin.
- **Drive Health** shows free space, available SMART data, writes and estimated drive health.
- **System Report** saves machine details and active tweaks to the desktop and copies the report to the clipboard. Review it before sharing.
- **Export Settings** saves LightBooster settings to a JSON file.
- **Import Settings** loads an earlier settings export.

#### System · 14

- **Stop Windows Updates (till 2038)** requests a long update pause. This can prevent security fixes from reaching your PC.
- **Disable Windows Copilot** applies the Windows policy to turn off Copilot.
- **Open Explorer to This PC** changes File Explorer's start page.
- **Disable Hibernation** turns off hibernation and frees the space used by its file.
- **Disable Fast Startup** makes Windows perform a full shutdown.
- **Classic Context Menu** restores the classic right-click menu.
- **Uninstall Edge** removes Microsoft Edge.
- **Undo Edge Uninstall** downloads and reinstalls Edge from Microsoft.
- **Disable Sticky Keys** turns off the accessibility feature itself.
- **Disable All Startup Apps** disables eligible startup entries together.
- **Startup Apps** lets you manage those entries individually.
- **DNS Test** compares lookup times for Cloudflare, Google, Quad9 and AdGuard.
- **Restore DNS** returns to the saved servers or automatic selection.
- **User Folders** moves supported personal folders to another drive.

</details>

<details>
<summary><strong>Performance</strong> · 33 entries</summary>

The counters show active switches in each group. **Comp Tweaks** has eight switches plus a selector. The NVIDIA and AMD groups have no counter.

#### Tweaks · 11

- **Game Mode** enables Windows Game Mode.
- **Game Session Mode** applies the temporary changes described above while a watched game runs.
- **Disable GameBar** turns off Game Bar and background recording.
- **Ultimate Plan** activates the Ultimate Performance power plan. It can increase power use.
- **Disable SysMain** stops the Windows app preloading service.
- **Disable Telemetry** stops the Windows diagnostic tracking service.
- **Low Visual Effects** reduces desktop animations and effects.
- **Disable Notifications** suppresses Windows notifications.
- **Disable CPU Throttling** turns off Windows power throttling for background work.
- **PCIe ASPM Off** disables PCI Express link power saving in the active power plan.
- **Keep Kernel in RAM** asks Windows to keep pageable kernel and driver code in memory.

#### Under 8GB RAM · 4

- **RAM Compress** enables memory compression and adjusts prefetch settings.
- **Block Background Apps** restricts apps that use Windows background permissions.
- **Disable HAGS** turns off hardware-accelerated GPU scheduling.
- **Service Trimmer Profile** disables the print spooler, search indexing, diagnostic tracking and downloaded maps services. This affects printing and search.

#### Comp Tweaks · 9

- **Priority Split** changes how Windows schedules foreground work. Choose High FPS, Low latency or Windows default.
- **MMCSS Game Priority** raises scheduling priority for the Windows multimedia Games task.
- **Disable GPU Preemption** asks the graphics scheduler to avoid interrupting GPU work.
- **Windowed Optimizations** enables the Windows presentation upgrade for compatible windowed games.
- **Disable Nagle's** changes how TCP sends and acknowledges small packets.
- **Disable Network Throttling** removes the Windows multimedia network processing limit.
- **Disable HPET** only saves your preference. The system timer stays unchanged.
- **Disable Dynamic Tick** changes idle timer behavior after a restart.
- **Pause Update Services** pauses automatic Windows updates while leaving the services used by Microsoft Store available. Security updates may be delayed.

#### Manual Network · 2

- **NIC Power Saving Off** disables power-saving features on active physical network adapters.
- **Game QoS DSCP 46** marks game traffic for networks that honor that priority. Both network switches require manual selection.

#### GPU · 4

- **Low Latency Mode On** applies the On profile globally on supported NVIDIA hardware.
- **Low Latency Mode Ultra** applies the more aggressive Ultra profile instead.
- **Radeon Anti-Lag** is a read-only entry for AMD latency control.
- **Radeon Chill** is also read-only. Adjust both Radeon options in AMD Software.

#### Presets · 3

- **High End PC** keeps kernel code in memory and selects NVIDIA Ultra when available.
- **Low End PC** reduces background work, enables memory compression and selects NVIDIA On when available.
- **Office PC** leaves mouse acceleration and notifications alone but can disable startup apps.

Presets also change settings in General and System. Review Windows Update and power settings after applying one.

</details>

## Game configuration

Close the game and back up its configuration. Use **Set Path** if automatic detection misses a file. Edits save automatically. **Lock** makes the file read-only, so unlock it before saving new settings in the game.

| Game | Controls | Settings and presets |
| --- | ---: | --- |
| Fortnite | Up to 24 | Display (6), graphics (16) and extras (2). Available controls depend on `GameUserSettings.ini`. **Comp** and **Max FPS** preserve resolution, window mode and FPS cap. |
| Roblox | 1 | Set the frame rate cap in `GlobalBasicSettings_13.xml`. |
| Apex Legends | 34 | Graphics (5), textures (5), shadows (5), effects (8), performance (4) and display (7). Choose **Competitive**, **Balanced** or **Ultra**. **Extras** adds launch options, Reflex and file recovery. |

## App downloads and Custom Windows

<details>
<summary><strong>Extra Apps</strong> · 26 apps and 7 Office options</summary>

Select one or more apps, then choose an action.

- **Download Only** saves verified installers to `%USERPROFILE%\Downloads\LightBooster`, even for apps already installed. Use **Open Folder** to find them. Some installers download more files when run.
- **Download & Install** starts immediately and can accept publisher and Microsoft Store terms. Select only apps you are licensed to use. Windows or a vendor may still require input.

Each tile shows its own progress. In install mode, LightBooster checks for the installed program or Store package. For Discord, Spotify, Lunar Client and Roblox Player, it also repairs missing or broken shortcuts. **Repaired** means LightBooster fixed an existing installation or its shortcuts. **Downloaded** means the installer was saved.

If a tile says **Failed** or **Check setup**, hover over it for details or use **Open Folder** to read `downloads.log`. Check whether setup is still running before retrying.

**Install Path** gives each supported app its own subfolder. **DEF** restores default locations. If an installer ignores your chosen folder, LightBooster also checks the app’s usual location.

**ChatGPT and Bluetooth Audio Receiver** use Microsoft Store. If WinGet is unavailable, LightBooster can use Microsoft's online installers. Both apps need internet and working Store services. If an earlier LightBooster version disabled those services, run LightBooster as administrator and restart Windows if the tile says **Restart needed**.

- **Browsers (4)** include Brave, Google Chrome, Opera and Opera GX.
- **Gaming (8)** includes Steam, Roblox, Medal, Lunar Client, EA app, SteelSeries GG, Ubisoft Connect and Epic Games Launcher.
- **Communication and media (5)** include Discord, Spotify, Meta Horizon Link, ChatGPT and Bluetooth Audio Receiver.
- **Utilities (9)** include AnyDesk, BitTorrent, Oracle VirtualBox, WinRAR, 7-Zip, Cisco Packet Tracer, Freebuff, Inno Setup Compiler and Obsidian.

**Cisco Packet Tracer 9.0.1** uses a local copy or a third-party Internet Archive mirror. LightBooster checks the file hash and Cisco signature. Review [Cisco's usage restrictions](https://www.cisco.com/c/dam/en_us/about/doing_business/legal/seula/cisco-packet-tracer-software.pdf) before downloading.

**Office** offers Word, Excel, PowerPoint and Access individually. The two-app pack includes Word and PowerPoint. The three-app pack adds Excel. The full pack includes all four.

Clicking an Office tile starts setup and may change an existing installation. You need an [Office LTSC 2024 volume license](https://learn.microsoft.com/en-us/office/ltsc/2024/deploy). LightBooster retrieves the [Office Deployment Tool](https://www.microsoft.com/en-us/download/details.aspx?id=49117) from Microsoft if needed. Shift-click to choose your own copy.

</details>

**Custom Windows** opens a set of Windows changes called a playbook in [AME Wizard](https://ameliorated.io/). Choose from ReviOS, AtlasOS, FSOS-X, UltraOS, SynergyOS and Z-LAG OS. LightBooster checks the unsigned wizard's file hash. Review the playbook separately before applying it.

**Playbook Builder** lets you assemble your own `.apbx` file from 41 choices across privacy (6), app removal (7), services (8), interface (6), networking (3), power (8) and security (3).

> [!WARNING]
> **Auto Tweaks** selects a profile based on RAM. It can change your power plan, DNS and Windows Update settings, clear temporary files, enable Auto Boost and adjust Fortnite and Roblox configs. It can continue if restore point creation fails. Some playbooks can remove Windows components or weaken security. **Reset All Tweaks** cannot recover deleted files or undo every third-party change.

## Updates, privacy and licensing

LightBooster uses elevated Windows scheduled tasks. It checks GitHub for releases and verifies signed update metadata and the installer hash before updating. Icons, downloads, DNS tests and ping measurements also contact external services.

The source is private. The [MIT license](https://opensource.org/license/mit) covers the author's own components. Keep the copyright and license notices when redistributing them. See `LICENSE.txt` and `ThirdPartyNotices.txt` in the installation folder. Third-party products have their own terms.
