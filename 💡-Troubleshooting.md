## 📝 Main Issues
- Make sure you have installed **US** version. **Europe** and **Atari** game versions are unsupported. You can replace your `Taz.exe` file from **US** version for compatibility
- **Demo** and **Pre-release** versions are unsupported
- Make sure your registry path is correct: `Settings -> Game Path`
- Make sure you have installed [Microsoft .NET Framework 4.8](https://go.microsoft.com/fwlink/?linkid=2088631)

## 🎞 Video Issues
- Make sure your **DirectPlay** component is enabled
- Make sure you have installed **DirectX 9.0c**
- Make sure you have correct video device in the `Settings -> Video`
- Make sure you have latest video drivers installed
- Try windowed / fullscreen mode
- Try another **GPU** (integrated / discrete graphics)

## 🎮 Control Issues
- Set **Vanilla** option for **Controls** settings and configure layout manually via `Settings -> Controls`

## 🛍️ Mod Issues
- Some mods can be incompatible with each other and may cause game crush in the specific scenarios
- Some heavy mods can require **4Gb Ram** patch

## 🪛 Specific Issues
- Try compatibility mode with **Windows XP SP3** for **Taz.exe**
- Try graphic wrappers or debug version of wrappers
- Make sure **Taz.exe** process is not already launched

## 🐞 FPS Bugs
The game is not designed for more than **60 FPS** refresh rate, use **Frame Limiter** or **FPS Cap** (**`F9`**) to avoid bugs:
- Slow UI animation
- Buggy Gladiatoons
- Broken chili pepper, particles, etc...

Also, you can cause some wall clipping bugs with low refresh rate: **~20 FPS**

## 🧪 Unstable Features
Some trainer features are unstable and can crash game in specific scenarios, use with caution:
- Alternate Lighting (**`F10`**)
- Player (**`F12` `PgUp` `PgDn`**)

## 📎 Misc Issues
- Game crush on debug cheats menu selection with Russian language - use [Russian language mod](https://gamebanana.com/mods/556918) with fixed cheat bugs
- Game crash on level leaderboards screen - make sure you have created user on **3rd save slot**
- Unpacking doesn't support **GameCube** (`.gc`) files - use **QuickBMS** with [blitz_games.bms](http://blitz_games.bms/) script
- **dgVoodoo** watermark can be removed with: `...\Taz Wanted\Wrappers\dgVoodoo2\dgVoodooCpl.exe`
- For custom game launchers, you can create shortcut or batch file: `Taz.exe Launched`