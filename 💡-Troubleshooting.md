## 📝 Main Issues
- Make sure you have installed **US** version. **Europe** and **Atari** game versions are unsupported. You can replace your `Taz.exe` file from any **US** version for compatibility
- **Demo** and **Beta** versions are also unsupported
- Make sure your registry path is correct: `Settings -> Game Path`

## 🎞 Video Issues
- Make sure your **DirectPlay** component is enabled
- Make sure you have installed **DirectX 9.0c**
- Make sure you have correct device in launcher video settings
- Make sure you have latest video drivers installed
- Try windowed / fullscreen mode
- Try another **GPU** (integrated / discrete graphics)

## 🎮 Control Issues
- Set **Vanilla** option in **Controls** settings and configure layout manually via `Settings -> Controls`

## ✅ Specific Issues
- Try compatibility mode with **Windows XP SP3** for **Taz.exe**
- Try graphic wrappers or debug version of wrappers
- Make sure **Taz.exe** process is not already launched

## 🐞 FPS Bugs
The game is not designed for more than **60 FPS** refresh rate, use **FPS Cap** (F9) to avoid bugs:
- Slow UI animation
- Buggy Gladiatoons
- Broken chili pepper, fireflies, droplets, etc...

Also you can cause some wall clipping bugs with low refresh rate: **~20 FPS**

## 🧪 Unstable Features
Some trainer features unstable and can crash game in specific scenarios, use with caution:
- Alternate Lighting
- Glover Ball Mode

## 📎 Misc Issues
- Game crush on debug cheats menu selection with russian language - use **mods** with fixed bugs
- Levels loaded from debug menu crashes on scoreboard - make sure you have created user on **3rd save slot**
- Unpacking doesn't support **GameCube** (.gc) files - use **QuickBMS** with [blitz_games.bms](http://blitz_games.bms/) script
- **dgVoodoo** watermark can be disabled with: `...\Taz Wanted\Wrappers\dgVoodoo2\dgVoodooCpl.exe`
- You can create batch or shortcut for custom game launchers: `Taz.exe Launched`