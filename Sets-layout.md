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
see below. Not all of these sets will be useful or relevant to you. This is a semi-exhaustive list of all supported fields.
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
        },
		geocolure = T{
			-- geocolure idle set, will be equipped when a geomancer has a luopan out
		},
        pets = T{
            default = T{
                -- a set shared between all pet actions for whatever pet you're using.
				-- 
            },
            bloodPact = T{
                -- your Blood Pact: Rage set
            },
			weaponskill = T{
				-- Puppetmaster Automaton weaponskill set
			},
			['<Action Name>'] = T{
				-- sets for specific actions. This will most commonly be used for beastmaster
			},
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
        },
		utsusemi = T{
			-- utsusemi set for ninja
		},
		wrongarts = T{
			-- set for casting spells in the wrong arts on scholar.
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
        },
		dummySongs = T{
			-- your set for casting dummy songs. This is provided for compatibility with gearswap based workflows
		},
		Geomancy = T{
			-- geomancy abilities are handled somewhat specially
		},
		geocolure = T{
			-- geocolure set for geomancer
		},
		indicolure = T{
			-- indicolure set for geomancer
		},
		enmity = T{
			-- enmity midcast set for Paladin and Rune Fencer
		},
		['Enfeebling Magic'] = T{
			-- specialist enfeebling sets, currently only supported on Red Mage. Will be extended for use by all jobs in a future update.
			default = T{
				-- base set for all enfeebling magic
			},
			skill = T{
				-- set for skill-based enfeebles. will be equipped for Distract III, Frazzle III, Poison, and Poison II
			},
			highSkill = T{
				-- specialized high cap set for skill-based enfeebles. used for Distract III and Frazzle III
			},
			lowSkill = T{
				-- specialized low cap set for skill-based enfeebles. used for Poison and Poison II
			},
			duration = T{
				-- specialized set for Inundation
			},
			mAccDuration = T{
				-- set for spells that want both magic accuracy and duration gear
				-- used for Sleep, Sleep II, Bind, Break, and Silence
			},
			mAccPotency = T{
				-- set for spells that want both enfeebling magic effect and magic accuracy
				-- used for Gravity and Gravity II
			},
			mAcc = T{
				-- set for spells that just want magic accuracy
				-- used for Frazzle, Frazzle II, Distract, Distract II, and Dispel
			},
			MND = T{
				-- set for spells that only scale on Mind
				-- used for Paralyze, Paralyze II, Addle, Addle II, Slow, and Slow II
			},
			INT = T{
				-- set for spells that only scale on Intelligence
				-- used for Blind and Blind II
			}
		},
		['Enhancing Magic'] = T{
			-- specialized enhancing magic sets, only currently supported for Red Mage.
			default = T{
				-- base set for all enhancing magic
			},
			skill = T{
				-- sets for spells that scale primarily on skill
				-- used for Aquaveil, Stoneskin, Temper, Temper II, Enspells, and Gainspells
			},
			duration = T{
				-- sets for spells that don't scale on skill, use duration gear
				-- used for Blink, Haste, Haste II, Flurry, Flurry II, and Barspells
			},
			gainspell = T{
				-- specialist gainspell gear, currently only relevant for Red Mage's Relic gloves +2 and higher.
			},
			targetOther = T{
				-- sets to use when casting enhancing magic on other players. Currently only relevant for the set bonus on Red Mage's Empyrean equipment
			}
		},
		helix = T{
			-- sets for casting helix spells on scholar
		},
		storm = T{
			-- sets for casting storm spells on scholar
		},
		barSpell = T{
			-- sets for casting Barspells on White Mage
		},
		barElement = T{
			-- sets for casting BarElement spells on White Mage
		},
		barStatus = T{
			-- sets for casting BarStatus spells on White Mage
		},
		naSpells = T{
			-- sets for casting -na spells on White Mage
		}
    },
    ability = T{
        default = T{}, -- the default set will throw a warning if not present, but it's not super necessary for abilities
        ['Ability Name'] = T{ -- Examples: Quick Draw, Angon, etc.

        },
		phantomRoll = T{
			-- phantom roll set for corsair
		},
		quickDraw = T{
			-- quick draw (<element> shot) set for corsair
		},
		jigs = T{
			-- jigs set for Dancer
		},
		steps = T{
			-- steps set for Dancer
		},
		sambas = T{
			-- sambas set for Dancer
		},
		enmity = T{
			-- enmity ability set for Paladin and Rune Fencer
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
    },
	settings = T{
		DummySongs = T{
			-- a lua array of song names that will be treated as dummy songs. (see sets.midcast.dummySongs)
		}
	}
}
```