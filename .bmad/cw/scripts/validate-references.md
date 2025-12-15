# CW Module Reference Validator

This task validates all file references in the CW module agents, ensuring no broken paths.

## Instructions

When executed, scan all agents in `.bmad/cw/agents/` and:

1. **Extract all file references** from each agent:
   - `task="path"` attributes
   - `tmpl="path"` attributes
   - `data="path"` attributes
   - `workflow="path"` attributes
   - `exec="path"` attributes
   - `<reference path="path">` elements

2. **Resolve variables** in paths:
   - Replace `{project-root}` with actual project root
   - Replace `{bmad_folder}` with `.bmad`

3. **Check each path exists** on the filesystem

4. **Report results**:

```
## CW Module Reference Validation Report

### Summary
- Agents scanned: X
- Total references: X
- Valid references: X
- Broken references: X

### Broken References (if any)
| Agent | Reference Type | Path | Status |
|-------|---------------|------|--------|
| agent-name | task | path/to/file | NOT FOUND |

### Valid References
All references validated successfully.
```

## Auto-Run Trigger

This validation should run:
- On module install/update
- When any agent file is modified
- On demand via `*validate-refs` command
