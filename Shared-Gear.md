If you have shared gear that is used as a baseline for all of your other sets, define a `shared.lua` file in your character directory.  
As an example, I have included my `shared.lua` for reference.

```lua
return T{
    general = T{
        Idle = T{
            Ammo = "Crep. Pebble",
            Head = "Nyame Helm",
            Neck = "Null Loop",
            Ear1 = "Eabani Earring",
            Ear2 = "Ethereal Earring",
            Body = "Nyame Mail",
            Hands = "Nyame Gauntlets",
            Ring1 = "Defending Ring",
            Ring2 = "Shneddick Ring",
            Back = "Solemnity Cape",
            Legs = "Nyame Flanchard",
            Feet = "Nyame Sollerets"
        }
    },
    precast = T{
        default = T{
            Ammo = "Sapience Orb",
            Neck = "Voltsurge Torque",
            Ear1 = "Loquacious Earring",
            Waist = "Channeler's Stone"
        }
    },
    weaponskill = T{
        default = T{
            Head = "Nyame Helm",
            Neck = "Fotia Gorget",
            Ear1 = "Moonshade Earring",
            Ear2 = "Ishvara Earring",
            Body = "Nyame Mail",
            Hands = "Nyame Gauntlets",
            Ring1 = "Cornelia's Ring",
            Ring2 = "Epaminondas' Ring",
            Waist = "Fotia Belt",
            Legs = "Nyame Flanchard",
            Feet = "Nyame Sollerets"
        }
    }
}
```