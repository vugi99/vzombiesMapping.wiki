
#### There is some placeholders (In vzombiesMapping/Placeholders) that can be used in your map to generate a vzombies map config file later

#### - VZ_Player_Spawn (Will define the max players on this map)
* No actor parameters

#### - VZ_MysteryBox
* No actor parameters

#### - VZ_Wallbuy
* Price : the weapon price
* Weapon Name : The name of the weapon, see weapons names here : [nanos-world-weapons](https://github.com/nanos-world/nanos-world-weapons/blob/master/Server/Index.lua)
* Max Ammo : the ammo that will be given if the player buys the weapon/ammo or if there's a max ammo

#### - VZ_Power (Only 1 per map)
* No actor parameters

#### - VZ_PackAPunch (Only 1 per map)
* No actor parameters

#### - Perks/* (Only 1 unique perk per map)
* No actor parameters

#### - MapInfo/VZ_MapZLimits_MAX (Only 1 per map) - Defines the max location on the Z axis that can be reached by Characters.
* No actor parameters

#### - MapInfo/VZ_MapZLimits_MAX (Only 1 per map) - Defines the max location on the Z axis that can be reached by Characters.
* No actor parameters

#### - VZ_Barricade
* Characters Z Offset : Modify it to match ground
* Spawn ID : The Spawn ID that is used in the VZ_Zombie_Spawn
* Room ID : In which room the barricade is (Default room : 1)
* Y Offset : Tweak it to avoid characters collisions with the things behind the barricade

#### - VZ_Zombie_Spawn (Only 1 per Spawn ID)
* Spawn ID : The Spawn ID of the barricade you want this zombie to reach.
* Room ID : In which room the spawn is (Only used for ground spawns)
* Ground Anim : Does the zombie will play the ground anim when spawning on this spawn

#### - VZ_Door
* Model : The static mesh model of the door (Placeholder scale will be used for the model)
* Between Rooms : Between which rooms this door is, buying this door will open these rooms if they are not already opened.
* Required Rooms : The required rooms to buy this door. (Room ID -1 : Map Power required)
* Price : Door price (Put 0 and required room -1 and it will open the door when power is turned on)

#### - MapInfo/VZ_General_MapInfo
* Spawn Nanos Sky : does the gamemode will spawn the nanos sky ?
* Time : {hours, minutes}
* Disabled Enemies : Add disabled enemies names (see Enemies Config table in Config.lua)
* Bosses enabled : are bosses enabled
* Sky Light Intensity : -1 for default, overwrite sky light intensity for nanos sky
* Sun Light Intensity : -1 for default, overwrite sun light intensity for nanos sky
* Multi-spawns : disable this to prevent VZ from adding more spawns
* Weather : the weather used for Sky.ChangeWeather, use the WeatherType, eg : Cloudy

#### - Teleporter/VZ_Teleporter_Start
* Distance : At which distance the teleporter can be activated
* Price : the teleporter use price
* Destination ID : The ID used in VZ_Teleporter_Destination ( and VZ_Teleporter_Back)
* Teleport Back Ms : the time in milliseconds to teleport the players to the Teleport Back destinations (Put 0 to not teleport back)
* Cooldown Ms : The teleporter cooldown in milliseconds
* Instant Teleporter : Does the teleporter is triggered when player enters it without needing to press Interact
* Bots Allowed : Are bots allowed to go through the teleporter

#### - Teleporter/VZ_Teleporter_Destination - The number of them for 1 destination ID is the number of people that can be teleported with 1 teleporter activation
* Destination ID : the ID used in the VZ_Teleporter_Start

#### - Teleporter/VZ_Teleporter_Back - Used to teleport back the players (if Teleport Back Ms is > 0), this number of them for 1 destination ID needs to be equal to the number of VZ_Teleporter_Destination for one destination
* Destination ID : the ID used in the VZ_Teleporter_Start

#### - VZ_Custom_Interact
* Distance : At which distance this can be activated
* Interact Text : the text that will be showed if the player can activate it
* Event Called : The event that will be called if the player activates it
```
-- Server
Events.Subscribe("CustomInteractTest", function(ply, InteractThing) -- InteractThing is the table passed to the gamemode to register custom interacts
    print("CustomInteractTest")
end)
```
```
-- Client
Events.Subscribe("CustomInteractTest", function(InteractThing) -- InteractThing is the table passed to the gamemode to register custom interacts
    print("CustomInteractTest")
end)
```

#### - VZ_Flashlight_Zone (Just scale it)
* No actor parameters

#### - VZ_Vault
* Spawn ID : The Spawn ID that is used in the VZ_Zombie_Spawn
* Room ID : In which room the vault is (Default room : 1)

#### - VZ_Wunderfizz
* No actor parameters

#### - VZ_Static_Mesh - Used to spawn in game static meshes
* Model : Which model it will use

#### - VZ_HellhoundSpawn - Used to spawn dogs or bosses
* Room ID : the room ID the spawn is in