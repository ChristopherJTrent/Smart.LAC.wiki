# Prerequisites
* A working [Ashita V4](https://github.com/AshitaXI/Ashita-v4beta) installation
* a working [LuAshitacast](https://github.com/ThornyFFXI/LuAshitacast) installation

# Editor Recommendations
I recommend using Visual Studio Code with the Sumneko Lua extension installed. This repo includes definition files for all of my custom types and objects, so the lua language server can work with them.

# Installation
I highly recommend installing Smart.LAC using Git. This allows you to install updates with a single command in your terminal. 

## Git installation
1) Open your terminal of choice and verify that git is installed. (`git --version`)  
2) Navigate to the root of your Ashita installation  
3) `cd` to `./config/addons/luashitacast`. (create this directory if it does not exist)  
4) Run `git clone https://github.com/ChristopherJTrent/Smart.LAC.git ./Smart.LAC`

### Git updates
1) `cd` to `<AshitaRoot>/config/addons/luashitacast/Smart.LAC`
2) run `git pull`  

## Manual installation
1) Download Smart.LAC using the green 'Code' button on the repo's main page.
2) place the contents of the Smart.LAC-master folder inside the zip files into your ashita installation at config/addons/luashitacast/Smart.LAC

### Manual updates
1) re-download Smart.LAC
2) Follow the installation instructions again

# Initial Setup
Log into the game on your chosen character, and run the chat command `/lac newlua`. This will create the necessary folders. Luashitacast uses your server ID to differentiate between different characters with the same name, so it's not as simple as just creating a folder with your character name.

Replace the contents of the generated lua file with the following 'boilerplate' code.
```lua
local smart = gFunc.LoadFile('smart.lac/smart.lua')
if not smart then return nil end

---@type sets
local sets = T{ -- the structure of the sets file is described on the github wiki

}

-- Weapon Groups Example
-- modes.enableWeaponGroups()
-- modes.registerWeaponGroup('example', {Main = "Ark Scythe", Sub = "Tenax Strap"})

-- Secondary Groups Example
-- modes.enableSecondaryGroups()
-- modes.registerSecondaryGroup('example', {Range = 'Mizukage-no-yumi, Ammo = "Wooden Arrow"})

-- Override Layers example
-- modes.enableOverrideLayers()
-- modes.registerOverride('Warp Ring', {
--     general = T{
--         Idle = T{
--             Ring1 = "Warp Ring"
--         }
--     }
-- })

return smart(sets)
```

For more information on the sets table, take a look at [Sets Layout](https://github.com/ChristopherJTrent/Smart.LAC/wiki/Sets-layout)