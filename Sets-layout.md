# The 'sets' Table
The 'sets' table is the beating heart of a Smart.LAC profile. Nearly anything you could ever want to do in game can be handled by simply defining a set for a given situation.  

# What is a "set"?
A set is a lua table with any or all of the following members (names are case-sensitive).
* Main
* Sub
* Range
* Ammo
* Head
* Neck
* Ear1
* Ear2
* Body
* Hands
* Ring1
* Ring2
* Back
* Waist
* Legs
* Feet

The value of these fields can be either a String, or a special Table. If it is a string, that string will be treated as the name of an item. 
> Note: If you have multiple items of the same name, and only reference them by name in your sets table, Luashitacast does not guarantee *which* of those items will be chosen.
  
For more information on how tables are handled as set member values, see the [LuAshitacast Docs](https://thornyffxi.github.io/LuAshitacast/profile.html)

# How do I lay out my sets table?
see below.
```lua
local sets = T{
    general = T{
        Idle = T{
            -- idle set, I recommend 50% -Damage Taken and some refresh/regen/regain as appropriate
        },
        Engaged = T{
            -- your TP set
        },
        Resting = T{
            -- your resting set, if you have one.
        },
        Dead = T{
            -- I don't know what gear you would want to wear when you're dead, but if you have a set for it, it goes here.
        },
        Zoning = T{
            -- See description for Dead.
        },
        buffs = T{
            ['<Buff_Name>'] = T{
                -- Your set for whatever buff it is.
            },
            -- example
            ['Charmed'] = T{
                Neck = "Lavalier +1"
            }
        }
    },
    weaponskill = T{
        default = T{
            -- Your basic weaponskill set, gear that's shared between all or most of your weaponskills.
            -- e.g
            -- Ear1 = "Moonshade Earring",
            -- Ear2 = "Ishvara Earring"
            -- Ring1 = "Epaminondas' Ring"
            -- Ring2 = "Cornelia's Ring"
        },
        ['<Weaponskill Name>'] = T{
            -- specific weaponskill sets, maybe you have a set specifically for Savage Blade.
        }
    },
    precast = T{
        default = T{
            -- Default precast set, includes things like Fast Cast and Quick Magic
        },
        buffs = T{
            -- any special precast sets when you have specific buffs
        }
    },
    midcast = T{
        default = T{
            -- default midcast set, includes things like Conserve MP and Spell Interruption Rate down
        },
        ['Skill Name'] = T{ --E.g. 'Elemental Magic', 'Enhancing Magic', or 'Divine Magic'
            -- sets for specific kinds of magic go here.
        },
        ['Spell Base Name'] = T{ -- The "Base Name" of a spell is the spell's name without rank, E.G. Aero IV's base name is Aero

        },
        buffs = T{
            -- any buff sets go here, E.G. Perpetuance or Ebullience for scholar
        }
    },
    ability = T{
        default = T{}, -- the default set will throw a warning if not present, but it's not super necessary for abilities
        ['Ability Name'] = T{ -- Examples: Quick Draw, Angon, etc.

        }
    },
    preshot = T{
        default = T{
            -- preshot set, includes Snapshot and Rapid Shot
        }
    },
    midshot = T{
        default = T{
            -- midshot set, includes ranged accuracy, ranged attack, true shot, and recycle
        },
        buffs = T{
            ['Buff Name'] = T{
                -- buff sets, E.G. Triple Shot
            }
        }
    },
    item = T{
        default = T{
            -- no clue if anyone in the history of FFXI has had a gearset specifically tailored to item use, but if you do, here's where you put it.
        }
    }
}
```