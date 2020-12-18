
# How to use RoBot
> *Read the **[Disclaimer](./Disclaimer)** before proceeding.*

There are 2 parts to RoBot, one being the controller and the other being the modules. The controller combines all the declared modules and provides the actual functionality. Meanwhile, the modules tell the controller what to do.

To setup the controller script, you must first import the RoBot controller.
```lua
local RoBot = loadstring(game:HttpGet("https://raw.githubusercontent.com/Supercolbat/RoBot/master/Controller.lua"))()
```
After this is done, you next have to create a global config variable. This config contains two required variables. One is `prefix` and the other is `modules`.  Note that modules might require you to include other variables, so make sure you know how any given module works.

Inside the modules variable, you include all the modules that you want the controller to use. You can either list a URL or a table.
> If you want to include the module in the same script, then you can declare the module first, then add the table name to `modules`.

Once you have finished setting everything up, you can then call `RoBot.start()` to run the bot.

Here is an example of what your controller script could look like.
```lua
local RoBot = loadstring(game:HttpGet("https://raw.githubusercontent.com/Supercolbat/RoBot/master/Controller.lua"))()

_G.RBCONFIG = {
    prefix = "!",
    modules = {"https://www.example.com/module.lua"}
}

RoBot.start()
```