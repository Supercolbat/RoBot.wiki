

# How to Create Plugins

To make a plugin, the first thing you need to do is import the plugin framework and create a new plugin.
```lua
local framework = loadstring(game:HttpGet("https://raw.githubusercontent.com/Supercolbat/RoBot/master/PluginFramework.lua"))()
local plugin = framework:NewPlugin()
local utils = plugin:utils()
```
As of right now, the only supported command is `:ChatCommand`, which adds a command that people can invoke chat.
```lua
plugin:ChatCommand(
    {"command", "aliases"},
    function()
        -- code
    end
)
```
Once you've finished adding all the commands, assuming you have the plugin in the same file as the controller, you would add the plugin into the plugins variable. Otherwise, end this file with `return plugin`.
```lua
_G.RBCONFIG = {
    prefix = "!",
    plugins = {plugin}
}
```

## Utility Functions
### :Chat(message, target="All")
The `:Chat` function sends `message` in the chat. The `target` variable defaults to "All".

### :HttpGet(url, parseJSON=false)
The `:HttpGet` makes a GET request to the given url. `parseJSON`, when set to true, will parse the string to a table in which you can read from. This variable defaults to false.

### :JoinString(string, separator=" ")
The `:JoinString` function joins a list of strings into one, separated by the `separator`, which defaults to a space.

## Examples
```lua
local framework = loadstring(game:HttpGet("https://raw.githubusercontent.com/Supercolbat/RoBot/master/PluginFramework.lua"))()
local plugin = PluginFramework:NewPlugin()
local utils = plugin:utils()

plugin:ChatCommand(
	{"random"},
	function()
		utils:Chat("hello")
	end
)

return plugin
```

<br />

```lua
local RoBot = loadstring(game:HttpGet("https://raw.githubusercontent.com/Supercolbat/RoBot/master/Controller.lua"))()
local framework = loadstring(game:HttpGet("https://raw.githubusercontent.com/Supercolbat/RoBot/master/PluginFramework.lua"))()

local exampleplugin = PluginFramework:NewPlugin()
local utils = exampleplugin:utils()

exampleplugin:ChatCommand(
	{"hello"},
	function()
		utils:Chat("hello")
	end
)

_G.RB_CONFIG = {
    prefix=";",
    plugins={exampleplugin}
}

RoBot:start()
```