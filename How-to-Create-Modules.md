

# How to Create Modules

To make a module, the first thing you need to do is import the module framework and create a new module.
```lua
local framework = loadstring(game:HttpGet("https://raw.githubusercontent.com/Supercolbat/RoBot/master/ModuleFramework.lua"))()
local module_ = framework:NewModule()
local utils = module_:utils()
```
As of right now, the only supported command is `:ChatCommand`, which adds a command that people can invoke chat.
```lua
module_:ChatCommand(
    {"command", "aliases"},
    function()
        -- code
    end
)
```
Once you've finished adding all the commands, assuming you have the module in the same file as the controller, you would add the module into the modules variable. Otherwise, end this file with `return module`.
```lua
_G.RBCONFIG = {
    prefix = "!",
    modules = {module_}
}
```
## Examples
```lua
local framework = loadstring(game:HttpGet("https://raw.githubusercontent.com/Supercolbat/RoBot/master/ModuleFramework.lua"))()
local module_= ModuleFramework:NewModule()
local utils = module_:utils()

module_:ChatCommand(
	{"random"},
	function()
		utils:chat("hello")
	end
)

return module_
```

<br />

```lua
local RoBot = loadstring(game:HttpGet("https://raw.githubusercontent.com/Supercolbat/RoBot/master/Controller.lua"))()
local framework = loadstring(game:HttpGet("https://raw.githubusercontent.com/Supercolbat/RoBot/master/ModuleFramework.lua"))()

local examplemodule = ModuleFramework:NewModule()
local utils = examplemodule:utils()

examplemodule:ChatCommand(
	{"hello"},
	function()
		utils:chat("hello")
	end
)

_G.RB_CONFIG = {
    prefix=";",
    modules={examplemodule}
}

RoBot:start()
```