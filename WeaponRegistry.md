Weapon Registry is a registry of all weapons within Veilstrike.

# Structure
```json
{
    "1ecdc56c-a187-11ee-8c90-0242ac120002": { // GUID for weapon.
        "Name": "M4A1",
        "TransformOffset": { // Offsets Default, Holster, and Holster2 is required keys with valid data.
            "Default": { // "Default" offset positioning for any animation that doesn't have a specific offset.
                "Position": {
                    "X": 0.057,
                    "Y": 0.366,
                    "Z": 0.018
                },
                "Rotation": {
                    "X": -86.8,
                    "Y": -96.5,
                    "Z": 6.7
                },
                "Scale": {
                    "X": 0.04,
                    "Y": 0.06,
                    "Z": 0.07
                }
            },
            "Holster": {
                "Position": {
                    "X": -0.316,
                    "Y": -0.24,
                    "Z": -0.045
                },
                "Rotation": {
                    "X": 85.2,
                    "Y": -173.3,
                    "Z": -154.7
                },
                "Scale": {
                    "X": 0.04,
                    "Y": 0.06,
                    "Z": 0.07
                }
            },
            "Holster2": {
                "Position": {
                    "X": -0.272,
                    "Y": -0.023,
                    "Z": 0.329
                },
                "Rotation": {
                    "X": 79.9,
                    "Y": -57.1,
                    "Z": -136.2
                },
                "Scale": {
                    "X": 0.04,
                    "Y": 0.06,
                    "Z": 0.07
                }
            }
        },
        "Animations": {
            "Weapon": {
                "Equip": false,
                "Unequip": false
            },
            "Character": {
                "Equip": "rifle-equip",
                "Unequip": "rifle-unequip"
            }
        },
        "Attachments": [],
        "FireRate": 2.0,
        "AmmoReserve": 120,
        "MagSize": 30,
        "ReloadSpeed": 1.2,
        "Damage": 12
    }
}
```
# Location
You can find it at ``res://assets/WeaponRegistry.json``.

# Mod Registry
With VeilstrikeModManager you can modify it by cloning your registry & adding your new registry with the VeilstrikeGDScriptSDK.

```GDScript
func _initialize(scene_tree: SceneTree) -> void:
	replace_resource_at("res://assets/WeaponRegistry.json", load_resource("mod://WeaponRegistry.json"))
```

You can also use the VeilstrikeLuaSDK which is packaged by default with Operation Veilstrike.

```lua
VeilstrikeLuaSDK.on_init(function(scene_tree)
	VeilstrikeLuaSDK.replace_resource_at("res://assets/WeaponRegistry.json", "mod://WeaponRegistry.json")
end)
```