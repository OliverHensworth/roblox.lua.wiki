# Misc
## Methods

`getIdFromUsername` - integer
misc:getIdFromUsername() returns the group Id.
```lua
local roblox = require("roblox.lua")
roblox.misc:getIdFromUsername(123456, function(userId)
    print(userId)
    --prints the userId
end)
```