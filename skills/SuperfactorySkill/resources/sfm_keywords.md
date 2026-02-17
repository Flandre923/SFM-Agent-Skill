# Super Factory Manager Keywords Reference

## Overview
This document provides a comprehensive reference for all keywords and commands available in Super Factory Manager (SFM) scripts.

## Table of Contents
1. [Core Keywords](#core-keywords)
2. [Time Keywords](#time-keywords)
3. [Input/Output Keywords](#inputoutput-keywords)
4. [Filter Keywords](#filter-keywords)
5. [Conditional Keywords](#conditional-keywords)
6. [Resource Type Keywords](#resource-type-keywords)
7. [Direction Keywords](#direction-keywords)
8. [Advanced Keywords](#advanced-keywords)

## Core Keywords

### `name`
**Purpose**: Defines the name of the program.
**Usage**: `name "Program Name"`
**Example**:
```
name "Furnace Manager"
```

### `every`
**Purpose**: Starts a trigger that runs at specified intervals.
**Usage**: `every [interval] [unit] do`
**Example**:
```
every 20 ticks do
    -- Commands here
end
```

### `do`
**Purpose**: Starts the block of commands for a trigger.
**Usage**: Used after time interval specification.
**Example**:
```
every 20 ticks do
    -- Commands start here
```

### `end`
**Purpose**: Ends a block of commands.
**Usage**: `end`
**Example**:
```
every 20 ticks do
    input from source
    output to destination
end -- Ends the trigger block
```

### `forget`
**Purpose**: Clears the input history to prevent carryover between operations.
**Usage**: `forget [labels]`
**Example**:
```
input from a
output to b
forget -- Clears all input history
input from c
output to d
```

## Time Keywords

### `ticks`
**Purpose**: Specifies time interval in game ticks (20 ticks = 1 second).
**Usage**: `every [number] ticks do`
**Example**:
```
every 20 ticks do -- Runs every second
    -- Commands
end
```

### `seconds`
**Purpose**: Specifies time interval in seconds.
**Usage**: `every [number] seconds do`
**Example**:
```
every 5 seconds do -- Runs every 5 seconds
    -- Commands
end
```

### `global`
**Purpose**: Uses the world clock instead of the manager's internal clock.
**Usage**: `every [interval] global [unit] do`
**Example**:
```
every 20 global ticks do -- Syncs with world clock
    -- Commands
end
```

### `plus`
**Purpose**: Adds an offset to the time interval.
**Usage**: `every [interval] plus [offset] [unit] do`
**Example**:
```
every 20 plus 5 ticks do -- Runs every 20 ticks with 5 tick offset
    -- Commands
end
```

### `g`
**Purpose**: Shorthand for `global`.
**Usage**: `every [interval]g [unit] do`
**Example**:
```
every 20g ticks do -- Shorthand for global
    -- Commands
end
```

## Input/Output Keywords

### `input`
**Purpose**: Defines items, fluids, gases, or energy to take from sources.
**Usage**: `input [quantity] [filters] from [sources] [sides]`
**Example**:
```
input from chest -- Takes all items from chest
input 64 iron_ingot from chest -- Takes 64 iron ingots
```

### `output`
**Purpose**: Defines where to send the collected resources.
**Usage**: `output [quantity] [filters] to [destinations] [sides]`
**Example**:
```
output to chest -- Sends all items to chest
output 32 to each furnace -- Sends 32 items to each furnace
```

### `from`
**Purpose**: Specifies the source of resources.
**Usage**: Used with `input` to specify where to take resources from.
**Example**:
```
input from chest, barrel -- Takes items from both chest and barrel
```

### `to`
**Purpose**: Specifies the destination for resources.
**Usage**: Used with `output` to specify where to send resources.
**Example**:
```
output to chest, barrel -- Sends items to both chest and barrel
```

### `each`
**Purpose**: Applies the operation to each matching block.
**Usage**: `output to each [label]`
**Example**:
```
output to each furnace -- Sends to every block labeled "furnace"
```

### `retain`
**Purpose**: Keeps a minimum amount of items in the source.
**Usage**: `input retain [amount] [item] from [source]`
**Example**:
```
input retain 1 coal from fuel_chest -- Keeps at least 1 coal in fuel chest
```

## Filter Keywords

### `except`
**Purpose**: Excludes specific items from the operation.
**Usage**: `input except [items] from [source]`
**Example**:
```
input except dirt from chest -- Takes everything except dirt
```

### `with`
**Purpose**: Includes only items with specific tags.
**Usage**: `input with [tags] from [source]`
**Example**:
```
input with #minecraft:wool from chest -- Takes only wool items
```

### `without`
**Purpose**: Excludes items with specific tags.
**Usage**: `input without [tags] from [source]`
**Example**:
```
input without #minecraft:wood from chest -- Excludes wood items
```

### Wildcards (`*`)
**Purpose**: Matches patterns in item names.
**Usage**: `input *pattern* from [source]`
**Example**:
```
input *ingot* from chest -- Takes any item with "ingot" in its name
```

## Conditional Keywords

### `if`
**Purpose**: Starts a conditional statement.
**Usage**: `if [condition] then`
**Example**:
```
if chest has iron_ingot then
    -- Commands if true
end
```

### `then`
**Purpose**: Starts the block of commands for a true condition.
**Usage**: Used after condition specification.
**Example**:
```
if chest has items then
    -- Commands here
end
```

### `else`
**Purpose**: Starts the block of commands for a false condition.
**Usage**: `else`
**Example**:
```
if chest has items then
    -- Commands if true
else
    -- Commands if false
end
```

### `has`
**Purpose**: Checks if a source has specific items.
**Usage**: `if [source] has [item]`
**Example**:
```
if chest has iron_ingot then
    -- Commands
end
```

### `gt`, `lt`, `ge`, `le`, `eq`
**Purpose**: Comparison operators for conditions.
**Usage**: `if [source] has [operator] [value] [item]`
**Example**:
```
if chest has gt 5 iron_ingot then -- If chest has more than 5 iron ingots
    -- Commands
end
```

### `not`
**Purpose**: Negates a condition.
**Usage**: `if not [condition]`
**Example**:
```
if not chest has iron_ingot then
    -- Commands if chest doesn't have iron ingots
end
```

### `and`, `or`
**Purpose**: Logical operators for combining conditions.
**Usage**: `if [condition] and/or [condition]`
**Example**:
```
if chest has iron_ingot and chest has gold_ingot then
    -- Commands if both conditions are true
end
```

## Resource Type Keywords

### `fluid::`
**Purpose**: Specifies fluid resources.
**Usage**: `input fluid:: from [source]`
**Example**:
```
input fluid:: from tank -- Takes all fluids from tank
input fluid::water from tank -- Takes only water
```

### `gas::`
**Purpose**: Specifies gas resources.
**Usage**: `input gas:: from [source]`
**Example**:
```
input gas:: from electrolyzer -- Takes all gases
input gas::hydrogen from electrolyzer -- Takes only hydrogen
```

### `forge_energy::` (and aliases)
**Purpose**: Specifies energy resources.
**Aliases**: `fe::`, `rf::`, `energy::`, `power::`
**Example**:
```
input forge_energy:: from generator -- Takes energy from generator
output fe:: to machine -- Sends energy to machine
```

## Direction Keywords

### `side`
**Purpose**: Specifies the side of a block to interact with.
**Usage**: `from [source] [side] side`
**Example**:
```
input from chest north side -- Takes from north side of chest
output to machine south side -- Sends to south side of machine
```

### Direction Names
**Available directions**: `north`, `south`, `east`, `west`, `up`, `down`, `left`, `right`, `front`, `back`
**Example**:
```
input from machine top side -- Takes from top of machine
output to machine bottom side -- Sends to bottom of machine
```

## Advanced Keywords

### `retain`
**Purpose**: Keeps a minimum amount of resources in the destination.
**Usage**: `output retain [amount] [item] to [destination]`
**Example**:
```
output retain 1 coal to each furnace -- Keeps at least 1 coal in each furnace
```

### `round`
**Purpose**: Starts a round-robin distribution.
**Usage**: `output [resources] to [destinations] round robin by [method]`
**Example**:
```
output to chest1, chest2 round robin by block -- Distributes to chests in rotation
```

### `robin`
**Purpose**: Completes the round-robin syntax.
**Usage**: Part of `round robin`
**Example**:
```
input from chest1, chest2 round robin by label -- Takes from chests in rotation
```

### `by`
**Purpose**: Specifies the method for round-robin distribution.
**Usage**: `round robin by [method]`
**Example**:
```
output to chests round robin by block -- Rotates between blocks
output to chests round robin by label -- Rotates between labels
```

### `empty`
**Purpose**: Specifies to only use empty slots in destinations.
**Usage**: `output to empty slots in [destination]`
**Example**:
```
output to empty slots in chest -- Only puts items in empty slots
```

### `slots`
**Purpose**: Specifies specific inventory slots to interact with.
**Usage**: `from [source] slots [numbers]` or `to [destination] slots [numbers]`
**Example**:
```
input from chest slots 0, 1, 2 -- Takes from specific slots
output to machine slots 3 -- Sends to slot 3
```

## Example Program

Here's a complete example program using many of these keywords:

```
name "Advanced Factory Manager"

-- Item transportation
every 20 ticks do
    input *ingot* from storage
    output to each furnace top side
    
    forget
    
    input coal from fuel_chest
    output retain 1 to each furnace bottom side
    
    forget
    
    input from each furnace bottom side
    output to成品_chest
end

-- Fluid transportation
every 30 ticks do
    input fluid::water from water_tank
    output 1000 fluid:: to each boiler
end

-- Energy management
every 10 ticks do
    input forge_energy:: from solar_panel
    output forge_energy:: to each machine
end

-- Conditional operation
every 60 ticks do
    if storage has lt 10 iron_ingot then
        input iron_ore from ore_chest
        output to each furnace
    end
end
```

## Summary

Super Factory Manager provides a rich set of keywords and commands for creating complex automation systems. By combining these keywords, you can create sophisticated scripts that handle everything from simple item transportation to complex multi-step manufacturing processes.

Remember that keywords are case-insensitive, and you can use comments (`--`) to document your scripts for better readability.
