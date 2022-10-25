The vzombiesMapping folder can be ignored when you export the files, it is not needed to load it in Nanos.

#### Exporting the level.
* Don't forget to put a navmesh.
* Put directional lights / Sky lights / Sky sphere / ... (Everyting related to the sky and global lights) to Editor Only and Editor Only Actor (Actor Settings) / Add the "Sun" tag to these actors. OR use VZ_General_MapInfo to disable "Spawn Nanos Sky"
* You can just package the project normally with your Asset Pack in it.
* Take your Asset Pack then put it in your Server/Assets/'MyAssetPackName' folder.
* Generate the Assets.toml with [ADK Assets.toml generator](https://docs.nanos.world/docs/next/assets-modding/creating-assets/adk-assets-development-kit#assetstoml-generator)
* Finish the Assets.toml config yourself (unreal_foler, icon, ...).
* Go to Server/Assets/'MyAssetPackName'/... (Map path) /'MyZombieMapName' then create a new folder called 'MyZombieMapName', Create a Map.toml file in it
* Generate the Map.toml content with the WBP_VZOMBIES_MapTomlGenerator

#### Exporting the vzombies config.
* Open your vzombies map.
* Right click on the vzombiesMapping/Generator/WBP_MapConfig_Generator
* Then click on 'Run Editor Utility Widget'
* Put your Asset Pack Name (Will be used for the doors models)
* Press Generate Config Script.
* Go to Server/Assets/'MyAssetPackName'/... (Map path) /'MyZombieMapName' then go in the folder named 'MyZombieMapName', then create a folder "Server" in it then create an Index.lua then put the generated config there.
* You can now just load the map with the vzombies gamemode.