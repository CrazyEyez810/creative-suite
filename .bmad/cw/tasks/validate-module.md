# Validate CW Module

Validates the CW module for broken references and missing config values.

## Execution Steps

### Step 1: Load Config Schema

Load `.bmad/cw/config.schema.yaml` and verify all required fields exist in `.bmad/cw/config.yaml`.

Report any missing required fields.

### Step 2: Scan Agent References

For each agent in `.bmad/cw/agents/`:

1. Read the agent file
2. Extract all path references:
   - `task="..."`
   - `tmpl="..."`
   - `data="..."`
   - `workflow="..."`
   - `exec="..."`
   - `<reference path="...">`
3. Resolve `{project-root}` and `{bmad_folder}` variables
4. Check if each referenced file exists

### Step 3: Report Results

Output a validation report:

```markdown
# CW Module Validation Report

## Config Validation
- Status: ✅ PASS / ❌ FAIL
- Missing fields: [list if any]

## Reference Validation
- Agents scanned: X
- References checked: X
- Broken references: X

### Issues Found
[List any broken references with agent name and path]

### Validation Complete
Module is ready for use / Module has issues that need fixing
```

## Usage

Run this task periodically or after making changes to ensure module integrity.
