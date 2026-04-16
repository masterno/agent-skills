---
name: design-analyzer
description: Analyze UI design from live pages or screenshots. Use when the user says "Analyze UI design", requests a design review, asks for layout/visual feedback, or wants design/feature improvements based on a screenshot or a local dev page. Prefer Browser MCP screenshots when available; otherwise request a user-provided screenshot.
---

# Design Analyzer

## Overview
Capture a UI screenshot (prefer Browser MCP) and deliver a concise design review with prioritized improvements, feature ideas, and a documented report.

## Workflow
1. **Acquire visuals**
   - If Browser MCP is available, use it to capture a screenshot from the target page.
   - If MCP is unavailable or not connected, ask the user to connect the extension or upload a screenshot.

2. **Understand page context**
   - Identify page name, user role (trainer/athlete/solo), and primary goals.
   - Note key sections: navigation, header, primary actions, data cards, lists, alerts, and footer.

3. **Evaluate design**
   - Hierarchy: headline prominence, primary vs secondary actions, content grouping.
   - Readability: contrast, typography scale, spacing, scan paths.
   - Actionability: how quickly a user can perform top tasks.
   - Consistency: icon style, card styling, button semantics, status colors.
   - Information architecture: ordering by urgency and intent.

4. **Produce recommendations**
   - Provide 5-10 actionable changes ordered by impact.
   - Include any quick wins (copy, spacing, contrast) and structural changes (layout, grouping).

5. **Create a report**
   - Write findings to `docs/design-reviews/<page>-design-review.md`.
   - If the path is not specified by the user, propose it and proceed when approved.

## Output Format (default)
- Summary
- High-impact changes
- IA and flow improvements
- Visual polish
- Feature hooks (optional)
- Next screens to review (optional)

## MCP Usage Notes
- Use `browser_snapshot` to confirm the page and key elements.
- Use `browser_screenshot` for the visual review.
- If multiple pages are requested, capture and label each screenshot separately.

## Rules
- Keep feedback specific and actionable.
- Avoid generic design advice.
- If the page is data-dense, prioritize clarity and triage speed.
