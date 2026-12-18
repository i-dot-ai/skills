# Capture

Use a browser tool that saves files and runs page scripts (Playwright MCP), or a Playwright script. Screenshot the state on base and branch (the base's nearest state if it lacks this one) at 1280×860 (unless the criterion names a size), with animations off and dev overlays hidden (such as Next.js's `nextjs-portal`).

**Mark** every visible change with `outline: 3px solid #d4351c` (no layout shift), starting from the verifier's elements and finding their base counterparts yourself:

- Number it within its criterion, with or without an image (1.1, 4.1), and label it above its top-left corner in two to four words ("2.1 compared with ICB"); if that would cover a label or text, just inside that corner.
- Removed: dashed, before only. Replaced: same number both sides, before label says what it was. Added inside an element: after only. Moved: same number both sides, "moved".
- No criterion: grey dashed "?" if inside the crop, and a note.

**Crop** each side to full width, covering its criterion marks and the counterparts of the other side's (for an addition, its container).

**Combine** in a small HTML page: title "<Page>, <state name>", then "Before" ("Before (nearest: <state>)" if so) and "After" side by side, each 640px wide, top-aligned, padded with white. Screenshot at 2× as `.acceptance/<page>-<state>.png`.
