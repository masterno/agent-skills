---
name: code-map-analyzer
description: Analyze inline code maps/architecture maps and improve implementation quality. Use when the user says "Analyze Code Map" or asks to compare a code map to the actual code, identify discrepancies, bugs, or improvements, produce a summary, checklist, and grade, and update a working document with findings and an improvement plan. The code map will be pasted inline.
---

# Code Map Analyzer

## Overview
Analyze a pasted code map against the actual code, report discrepancies/risks/improvements, produce a graded summary, and drive a concrete improvement checklist with tests and documentation updates.

## Workflow
1. **Ingest the code map**
   - Treat the map as a hypothesis. Extract key flows, entry points, and file/line anchors.
   - Ask only minimal clarifying questions if paths or scopes are unclear.

2. **Verify against code**
   - Locate referenced files and functions.
   - Confirm control flow, data flow, and state changes match the map.
   - Note any missing steps, incorrect ownership, outdated references, or mismatched side effects.

3. **Find issues and opportunities**
   - Identify discrepancies, bugs, and risk areas.
   - Flag performance, correctness, and maintainability improvements.
   - Call out anything that impacts user-facing behavior or data integrity first.

4. **Produce required outputs**
   - Summary of findings (short, decision-ready)
   - Findings list ordered by severity
   - Improvement opportunities list
   - Implementation checklist
   - Grade (A–F) with rationale

5. **Implement improvements when approved**
   - Apply targeted fixes with minimal surface area.
   - Update or add tests when relevant and useful.
   - Run focused tests for changed areas and report results.

6. **Update the working document**
   - Write a document that captures findings, completed work, remaining checklist items, tests run, and updated grade.
   - If the user provides a path, use it; otherwise propose a sensible path and confirm.

## Output Format (default)
Use this structure unless the user requests otherwise:

- Summary
- Findings (ordered by severity)
- Improvement opportunities
- Checklist (with [x] and [ ] status)
- Grade
- Tests run
- Next steps (optional)

## Implementation Rules
- Prefer reading the actual code over trusting the map.
- Call out any mismatch between the map and code explicitly.
- If improvements are implemented, keep changes tight and add tests where they add confidence.
- Always report test commands executed and results.
- If tests are not run, say so and why.

## Notes
- The code map is pasted inline by the user.
- The skill should not rely on external references unless explicitly requested.

