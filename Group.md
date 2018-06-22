# Group
## Properties

`id` - integer
[GROUP].id returns the group Id.
```lua
local roblox = require("roblox.lua")
roblox.group(123456, function(groupInfo)
    print(groupInfo.id)
    --prints the group id
end)
```

`name` - string
[GROUP].name returns the group's name.
```lua
local roblox = require("roblox.lua")
roblox.group(123456, function(groupInfo)
    print(groupInfo.name)
    --prints the group name
end)
```

`description` - string
[GROUP].description returns the group's description.
```lua
local roblox = require("roblox.lua")
roblox.group(123456, function(groupInfo)
    print(groupInfo.description)
    --prints the group description
end)
```

`description` - string
[GROUP].description returns the group's description.
```lua
local roblox = require("roblox.lua")
roblox.group(123456, function(groupInfo)
    print(groupInfo.description)
    --prints the group description
end)
```

`owner` - table
[GROUP].owner returns the group's owner.
```lua
local roblox = require("roblox.lua")
roblox.group(123456, function(groupInfo)
    print(groupInfo.owner.userId)
    --prints the owner's userid

    print(groupInfo.owner.username)
    --prints the owner's username
end)
```

`shout` - table
[GROUP].shout returns the group's shout.
```lua
local roblox = require("roblox.lua")
roblox.group(123456, function(groupInfo)
    print(groupInfo.shout.body)
    --prints the shout's body

    print(groupInfo.shout.poster.userId)
    --prints the shout poster's userId

    print(groupInfo.shout.poster.username)
    --prints the shout poster's username
end)
```

`created` - table
[GROUP].created returns when the group is created.
```lua
local roblox = require("roblox.lua")
roblox.group(123456, function(groupInfo)
    print(groupInfo.created)
    --prints the date in the format: SortableDateTimePattern
```
