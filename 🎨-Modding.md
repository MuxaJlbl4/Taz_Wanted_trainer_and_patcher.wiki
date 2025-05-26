Game mods can be found here: [https://gamebanana.com/mods/games/21253](https://gamebanana.com/mods/games/21253)

### 📔 Example

As a mod example, you can add a rocket bike to the level:

1. Unpack any `.pc` package with a `.lom` file
2. Add a **MOTION** object to the `.lom` file for the **Level** object:
```c
Level
{
    ...
	Object
	{
		Name = "MOTION"
		SPECIALTYPE = "VEHICLE"
		TYPE = "ROCKETBIKE"

		Instance
		{
			Name = "MOTION00"
			PosX = 0.000
			PosY = 0.000
			PosZ = 0.000
			RotX = 0.000
			RotY = 0.000
			RotZ = 0.000
			RotW = -1.000
			SclX = 1.000
			SclY = 1.000
			SclZ = 1.000
		}
	}
    ...
}
```
3. Replace **PosX/Y/Z** with the corresponding **STARTPOSITION** (or any other) values
4. Copy `\objects\motion.obe` from `vrgrandc.pc` to your unpacked `objects` folder
5. Repack results back as a `.pc` package and place it to the `Mods` game folder