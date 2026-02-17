# Agent Skill Framework

## Overview
A simple, language-agnostic framework for building and managing Agent Skills.

## Directory Structure

```
.
├── skills/           # Directory for skill implementations
├── tools/            # Directory for tool implementations
├── config/           # Configuration files
├── docs/             # Documentation
├── examples/         # Example skills and tools
└── scripts/          # Utility scripts
```

## Getting Started

1. **Add a new skill**:
   - Create a directory under `skills/` with your skill name
   - Add a `SKILL.md` file to define the skill
   - Add implementation files as needed

2. **Add a new tool**:
   - Create a directory under `tools/` with your tool name
   - Add a `TOOL.md` file to define the tool
   - Add implementation files as needed

3. **Configure**:
   - Add configuration files to `config/` directory

4. **Run scripts**:
   - Use scripts in `scripts/` directory for management tasks

## Skill Definition

Skills are defined using a `SKILL.md` file with the following structure:

```markdown
# Skill Name

## Description
Skill description here.

## Inputs
- **parameter1**: type - Description
- **parameter2**: type - Description

## Outputs
- **result1**: type - Description
- **result2**: type - Description

## Dependencies
- Dependency 1
- Dependency 2

## Usage
```json
{
  "skill": "skill_name",
  "inputs": {
    "parameter1": "value1",
    "parameter2": "value2"
  }
}
```

## Tool Definition

Tools are defined using a `TOOL.md` file with a similar structure to skills.

## Next Steps

Provide specific skill requirements to implement custom functionality.
