# Super Factory Manager Best Practices

## Overview
This document provides best practices and guidelines for writing effective and efficient Super Factory Manager (SFM) scripts.

## Script Organization

### Naming Conventions
- Use descriptive program names that reflect the script's purpose
- Use consistent labeling for blocks (e.g., `input_chest`, `furnace_array`)
- Avoid spaces in labels (use underscores instead)

### Code Structure
- Group related operations together
- Use comments to explain complex logic
- Keep scripts focused on a single purpose
- Use proper indentation for readability

## Performance Optimization

### Tick Interval
- Use `every 20 ticks do` for most operations
- Avoid using intervals shorter than 10 ticks
- Adjust interval based on the task's urgency

### Operation Efficiency
- Minimize the number of output operations
- Use batch operations instead of individual transfers
- Combine multiple destinations in a single output command
- Use directional inputs/outputs for faster processing

### Inventory Management
- Use appropriately sized inventories
- Avoid unnecessary item shuffling
- Implement proper buffering to prevent bottlenecks

## Common Patterns

### Basic Item Transfer
```
every 20 ticks do
    input from source
    output to destination
end
```

### Filtered Transfers
```
every 20 ticks do
    input "minecraft:iron_ingot" from source
    output to destination
end
```

### Multi-Step Processes
```
every 20 ticks do
    -- Step 1
    input from source1
    output to process1
    
    forget
    
    -- Step 2
    input from process1
    output to process2
    
    forget
    
    -- Step 3
    input from process2
    output to destination
end
```

## Troubleshooting Guide

### Common Issues

#### Items Not Moving
- **Possible Cause**: Labels not assigned correctly
- **Solution**: Check label assignments with the Label Gun

#### Performance Lag
- **Possible Cause**: Too many output operations
- **Solution**: Combine operations and use batch transfers

#### Script Errors
- **Possible Cause**: Syntax errors or invalid commands
- **Solution**: Check script syntax and command order

#### Inconsistent Behavior
- **Possible Cause**: Missing FORGET commands
- **Solution**: Add FORGET between unrelated operations

### Debugging Tips
- Start with simple scripts and build complexity
- Test individual components separately
- Use the Label Gun to verify connections
- Hover over the Program Disk to see error messages

## Advanced Techniques

### Conditional Logic
- Use multiple scripts for different conditions
- Implement state management through inventory contents
- Use redstone signals to trigger specific operations

### Scaling Systems
- Design modular scripts that can be easily expanded
- Use consistent labeling conventions for scalability
- Implement proper buffering for large-scale systems

### Cross-Mod Integration
- AE2 Integration: Use interfaces for high-speed transfers
- Mekanism Integration: Handle gases and fluids properly
- Thermal Integration: Manage energy and fluids efficiently

## Performance Benchmarks

### Item Transfer Rates
- **SFM**: Up to 3,456 items/second with minimal lag
- **LaserIO**: Up to 11,520 items/second but higher lag
- **EnderIO**: ~1,000 items/second with moderate lag

### Server Impact
- **SFM**: ~120-180 µs/t for high-speed transfers
- **LaserIO**: ~185 µs/t for comparable throughput
- **Ducts**: ~200-300 µs/t for lower throughput

## Conclusion

By following these best practices, you can create efficient, reliable SFM scripts that will help you automate your Minecraft factory with minimal server impact. Remember to start simple, test thoroughly, and optimize incrementally for the best results.
