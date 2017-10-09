Here you can find additional information about the mod and certain features that aren't available or explained via the ingame menu.  

# Blacklist weapons and mods
You can blacklist certain weapons and mods by name or category, those weapons and mods will not show up as part of a randomized loadout. Simply edit the file "player_randomizer_blacklist.txt" in the saves directory and add names or types between the corresponding brackets.  
The file will be created once you have used the Randomizer menu and looks like this by default:  
`{"weapon_types":[],"mod_types":[],"weapons":[],"mods":[]}`  
  
If you want to block a weapon category, add its name between the brackets after "weapon_types", if you want to block a specific weapon, use "weapons", block a mod type by using "mod_types" and a certain mod by using "mods".  
Your file could look something like this:   
`{"weapon_types":["minigun","grenade_launcher"],"mod_types":["custom","ammo"],"weapons":["m249"],"mods":["wpn_fps_upg_m4_m_straight_vanilla"]}`  
  
This would block all weapons that fall into the category "minigun" or "grenade_launcher" as well as the KSP LMG ("m249") and block weapon mods of the type "custom" (which is fire mode mods) or "ammo" as well as the Vintage Mag for the Car-4 weapon family ("wpn_fps_upg_m4_m_straight_vanilla").  
  
If you need to find out weapon or mod IDs, check the [modworkshop wiki](https://modworkshop.net/wiki.php).