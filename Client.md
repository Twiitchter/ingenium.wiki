# _affiliation.lua

<br>

## Contents

<br>

Contains a relationship table based on the default groups, plus any additional custom groups you may manage, to then iterate over in loops to set aggression, peace or other factors.

<br>

## Functions

<br>

### c.affil.GetGroups()

```lua
--- Returns Groups after merging the default and Newly created groups.
function c.affil.GetGroups()
    local newgroups = c.table.merge(groups, defaultgroups)
    return newgroups
end
```

<br>

### c.affil.AddGroupToTable(name, grouphash, relations)

```lua
--- [Internal Function] - Add the created group to a table.
---@param name string "Name of group : 'NAME'"
---@param grouphash string "Hash number of the group, typically starts with: '0x'"
---@param relations table "'Table of relations to iterate over : {["Companion"] = {}, ["Respect"] = {}, ["Like"] = {}, ["Nutral"] = {}, ["Dislike"] = {}, ["Hate"] = {}}'"
function c.affil.AddGroupToTable(name, grouphash, relations)
    if not groups[name] then
        groups[name] = {["hash"] = grouphash, ["relations"] = relations} 
    end
end
```

<br>

### c.affil.CreateGroup(name, relations)

```lua
--- Returns the cappitalized name as entered and hash of the new group.
---@param str string "Can be lower case, will convert to UPPERCASE"
---@param relations table "'Table of relations to iterate over : {["Companion"] = {}, ["Respect"] = {}, ["Like"] = {}, ["Nutral"] = {}, ["Dislike"] = {}, ["Hate"] = {}}'"
function c.affil.CreateGroup(str, relations)
    local name = c.check.String(string.upper(str))
    local _, grouphash = AddRelationshipGroup(name)
    c.affil.AddGroupToTable(name, grouphash, relations)
    return name, grouphash
end
```

<br>

# _animations.lua

<br>

## Contents

<br>

Provides a few premade animations as an example, registered to event, bound to command within _commands.lua.

<br>

# _anti.lua

<br>

# _blips.lua

<br>

# _callbacks.lua

<br>

# _cameras.lua

<br>

# _commands.lua

<br>

# _data.lua

<br>

# _death.lua

<br>

# _decorators.lua

<br>

# _doors.lua

<br>

# _events.lua

<br>

# _functions.lua

<br>

# _items.lua

<br>

# _markers.lua

<br>

# _modifiers.lua

<br>

# _nui.lua

<br>

# _status.lua

<br>

# _text.lua

<br>

# _time.lua

<br>

## Contents

<br>

### c.time.GetTime()

<br>

Gets the time set by the server, leveraging convar "Time" 
Note - "Server Time" is the convar for the real time of the server where is hosted, Pre being altered.

<br>

```lua
--- Get the current server time based on the GetConvar("Time").
function c.time.GetTime()
    local time = GetConvar("Time", "00:00")
    local hour = tonumber(time:sub(1,2))
    local min = tonumber(time:sub(4,5))
    return {hour, min}
end
```
<br>

### c.time.UpdateTime()

<br>

This alters a local variable that is then used on a loop to set the time constantly.
I used to leverage a set milliseconds per minute native.
But it stopped working at some point... to test out again eventually.

<br>

```lua
-- Set a timeout loop to request the time again.
function c.time.UpdateTime()
    time = c.time.GetTime()
    local function Do()
        time = c.time.GetTime()
        SetTimeout(c.min, Do)
    end
    SetTimeout(c.min, Do)
end
```

# _var.lua

<br>

# client.lua

<br>
