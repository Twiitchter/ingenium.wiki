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

# _animations.lua

## Contents

Provides a few premade animations as an example, registered to event, bound to command within _commands.lua.

# _anti.lua

# _blips.lua

# _callbacks.lua

# _cameras.lua

# _commands.lua

# _data.lua

# _death.lua

# _decorators.lua

# _doors.lua

# _events.lua

# _functions.lua

# _items.lua

# _markers.lua

# _modifiers.lua

# _nui.lua

# _status.lua

# _text.lua

# _time.lua

# _var.lua

# client.lua
