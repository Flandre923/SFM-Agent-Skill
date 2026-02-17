# Super Factory Manager Programming Guide

## Overview
This guide provides comprehensive instructions for writing effective Super Factory Manager (SFM) scripts for Minecraft factory automation.

## Table of Contents
1. [Getting Started](#getting-started)
2. [SFM Syntax Basics](#sfm-syntax-basics)
3. [Common Commands](#common-commands)
4. [Advanced Concepts](#advanced-concepts)
5. [Performance Optimization](#performance-optimization)
6. [Troubleshooting](#troubleshooting)
7. [Example Scripts](#example-scripts)

## Getting Started

### Required Items
- 1x Factory Manager
- 1x Program Disk
- 1x Label Gun
- (Optional) Inventory Cables

### Basic Setup
1. Place the Factory Manager in the world
2. Connect it to your inventories using Inventory Cables
3. Insert the Program Disk into the Manager's GUI
4. Paste your script into the manager GUI
5. Use the Label Gun to assign labels to blocks

## SFM Syntax Basics

### Program Structure
```
name "Program Name"

every 20 ticks do
    -- Command 1
    -- Command 2
end
```

### Comments
- Use `--` for single-line comments
- Comments are ignored by the interpreter

### Input/Output Commands
```
-- Basic item movement
input from source
output to destination

-- With quantity
input 64 from source
output to destination

-- With item filtering
input "minecraft:cobblestone" from source
output to destination

-- With exceptions
input except "minecraft:dirt" from source
output to destination
```

### Time Intervals
```
-- Run every 20 ticks (1 second)
every 20 ticks do
    -- Commands
end

-- Run every 10 ticks (0.5 seconds)
every 10 ticks do
    -- Commands
end
```

## Common Commands

### Item Transportation
```
-- Move all items
input from chest
output to furnace

-- Move specific items
input "minecraft:iron_ingot" from chest
output to furnace

-- Move items with regex
input *ingot* from chest
output to furnace

-- Move items with tags
input with #minecraft:wool from chest
output to chest2
```

### Fluid Transportation
```
input fluid:: from tank
output fluid:: to generator
```

### Energy Transportation
```
input forge_energy:: from energy_cube
output forge_energy:: to machine
```

### Gas Transportation
```
input gas:: from electrolyzer
output gas:: to reactor
```

### Directional Commands
```
-- Specify sides
input from chest north side
output to furnace south side

-- Use each for multiple blocks
input from chest
output to each furnace
```

### The FORGET Command
```
every 20 ticks do
    -- First operation
    input from source1
    output to destination1
    
    -- Clear previous operations
    forget
    
    -- Second operation
    input from source2
    output to destination2
end
```

## Advanced Concepts

### Retain Command
```
-- Keep at least 1 item in the destination
input from source
output retain 1 to destination
```

### Multiple Sources
```
-- Input from multiple sources
input from chest1, chest2
output to furnace
```

### Multiple Items
```
-- Input multiple item types
input "minecraft:iron_ingot", "minecraft:gold_ingot" from chest
output to furnace
```

### Complex Filtering
```
-- Combine filters
input "minecraft:iron_*" except "minecraft:iron_ore" from chest
output to furnace
```

## Performance Optimization

### Key Performance Considerations
1. **Batch Processing**: SFM can move up to 64 items per slot per output
2. **Tick Rate**: Use appropriate tick intervals (20 ticks = 1 second)
3. **Output Count**: Each output operation has a small performance cost
4. **Inventory Size**: Larger inventories take longer to process

### Optimization Techniques
```
-- Good: Use batch operations
input from chest
output to each furnace

-- Better: Use directional inputs/outputs
input from chest north side
output to each furnace south side

-- Best: Combine operations when possible
input from chest
output to furnace1, furnace2, furnace3
```

### Performance Comparison
- SFM is typically more server-friendly than other transportation mods
- Can move 3,456 items per second with minimal performance impact
- Scales well with multiple interfaces

## Troubleshooting

### Common Issues
1. **Labels Not Assigned**: Ensure you've properly labeled all blocks
2. **Items Not Moving**: Check inventory connections and filter syntax
3. **Performance Lag**: Reduce the number of output operations
4. **Script Errors**: Check syntax and command order

### Debugging Tips
- Hover over the Program Disk to see errors
- Use simple scripts to test individual components
- Check block connections with Inventory Cables
- Verify label assignments with the Label Gun

## Example Scripts

### Simple Item Movement
```
name "Simple Item Transfer"

every 20 ticks do
    input from source
    output to destination
end
```

### Furnace Automation
```
name "Furnace Manager"

every 20 ticks do
    input from "to be smelted"
    output 8 to each furnace top side
    
    forget
    
    input from fuel
    output retain 1 to each furnace bottom side
    
    forget
    
    input from furnace bottom side
    output to results
end
```

### AE2 Processor Production
```
name "AE2 Processors"

-- Silicon to stage_1
every 20 ticks do
    input "ftbic:silicon"
    from stage_0
    output retain 1 to each stage_1 north side
end

-- Redstone to stage_3
every 20 ticks do
    input "minecraft:redstone"
    from stage_0
    output retain 1 to each stage_3 north side
end

-- Printed Silicon to stage_3
every 20 ticks do
    input "ae2:printed_silicon"
    from stage_0, stage_1
    output retain 1 to each stage_3 bottom side
end
```

### Mekanism Ethylene Production
```
name "Ethylene Production"

every 20 ticks do
    -- Energy transfer
    input forge_energy:: from energy_cube
    output forge_energy:: to each electrolyzer
    output forge_energy:: to each reactor
    
    forget
    
    -- Water transfer
    input fluid:: from water_tank
    output fluid:: to each electrolyzer
    output fluid:: to each reactor
    
    forget
    
    -- Hydrogen transfer
    input gas:: from electrolyzer
    output gas:: to each reactor
    
    forget
    
    -- Biofuel transfer
    input from biofuel_tank
    output to each reactor
    
    forget
    
    -- Ethylene collection
    input gas:: from each reactor
    output gas:: to ethylene_tank
end
```

## Best Practices

1. **Use Descriptive Names**: Name your programs and labels clearly
2. **Comment Your Code**: Explain complex operations
3. **Test Incrementally**: Build and test small parts first
4. **Optimize for Performance**: Use batch operations and appropriate tick rates
5. **Keep It Simple**: Use the simplest solution that meets your needs
6. **Backup Your Scripts**: Save copies of working programs
7. **Use FORGET**: Clear operation history when switching tasks
8. **Label Consistently**: Use consistent labeling conventions

## Conclusion

Super Factory Manager is a powerful tool for Minecraft factory automation. By following these guidelines and best practices, you can create efficient, reliable scripts that will help you automate complex factory processes with minimal performance impact.
