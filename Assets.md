# Assets
## Properties

`name` - string
[ASSET].name returns the name.
```lua
local roblox = require("roblox.lua")
roblox.asset(123456, function(assetInfo)
    print(assetInfo.name)
    --prints the asset's name
end)
```

`description` - string
[ASSET].description returns the description.
```lua
local roblox = require("roblox.lua")
roblox.asset(123456, function(assetInfo)
    print(assetInfo.description)
    --prints the asset's description
end)
```

`creator` - string
[ASSET].creator returns a table.
```lua
local roblox = require("roblox.lua")
roblox.asset(123456, function(assetInfo)
    print(assetInfo.creator.name)
    --prints the asset's creator's name

    print(assetInfo.creator.id)
    --prints the asset's creator's id

    print(assetInfo.creator.creatorType)
    --prints the asset's creator's type ("user" for a user creator, or "group" for a group creator)
end)
```

`created` - string
[ASSET].created returns the created date.
```lua
local roblox = require("roblox.lua")
roblox.asset(123456, function(assetInfo)
    print(assetInfo.created)
    --prints the date in the format: SortableDateTimePattern
end)
```

`lastUpdate` - string
[ASSET].lastUpdate returns the date when it was last updated.
```lua
local roblox = require("roblox.lua")
roblox.asset(123456, function(assetInfo)
    print(assetInfo.lastUpdate)
    --prints the date in the format: SortableDateTimePattern
end)
```

`price` - integer
[ASSET].price returns the price of the asset
```lua
local roblox = require("roblox.lua")
roblox.asset(123456, function(assetInfo)
    print(assetInfo.price)
    --prints the price
end)
```

`sales` - integer
[ASSET].sales returns how many sales have been made.
```lua
local roblox = require("roblox.lua")
roblox.asset(123456, function(assetInfo)
    print(assetInfo.sales)
    --prints how many sales have been made
end)
```

`isNew` - boolean
[ASSET].isNew returns true if it's new, otherwise it returns false
```lua
local roblox = require("roblox.lua")
roblox.asset(123456, function(assetInfo)
    print(assetInfo.isNew)
    --prints true or false
end)
```

`isLimited` - boolean
[ASSET].isLimited returns true if it's limited, otherwise it returns false
```lua
local roblox = require("roblox.lua")
roblox.asset(123456, function(assetInfo)
    print(assetInfo.isLimited)
    --prints true or false
end)
```

`isLimitedUnique` - boolean
[ASSET].isLimitedUnique returns true if it's limited and unique, otherwise it returns false
```lua
local roblox = require("roblox.lua")
roblox.asset(123456, function(assetInfo)
    print(assetInfo.isLimitedUnique)
    --prints true or false
end)
```

`remaining` - integer
[ASSET].remaining returns how many are left
```lua
local roblox = require("roblox.lua")
roblox.asset(123456, function(assetInfo)
    print(assetInfo.remaining)
    --prints how many are left
end)
```