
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

#### - VZ_Door
* Model : The static mesh model of the door (Placeholder scale will be used for the model)
* Between Rooms : Between which rooms this door is, buying this door will open these rooms if they are not already opened.
* Required Rooms : The required rooms to buy this door. (Room ID -1 : Map Power required)
* Price : Door price (Put 0 and required room -1 and it will open the door when power is turned on)
