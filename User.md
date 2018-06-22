# User
## Properties

`id` - integer
[USER].id returns the user's Id.
```lua
local roblox = require("roblox.lua")
roblox.user(123456, function(userInfo)
    print(userInfo.id)
    --prints the user's id
end)
```

`username` - string
[USER].username returns the user's name.
```lua
local roblox = require("roblox.lua")
roblox.user(123456, function(userInfo)
    print(userInfo.username)
    --prints the user's username
end)
```


`isOnline` - boolean
[USER].isOnline returns true if the player is online, otherwise it returns false.
```lua
local roblox = require("roblox.lua")
roblox.user(123456, function(userInfo)
    print(userInfo.isOnline)
    --prints if the user is online
end)
```
