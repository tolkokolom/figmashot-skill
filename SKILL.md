---
name: figmashot
description: Capture a browser page/element and push it into a Figma file
---

# Figmashot

Capture the current browser page (or a specific element) and push it into a Figma file.

## Usage

```
/figmashot                          # Capture full page, ask where to put it
/figmashot <figma-url>              # Capture full page into that Figma file
/figmashot <figma-url> <selector>   # Capture a specific CSS selector
```

## Steps

1. **Parse arguments**
   - If a Figma URL is provided, extract `fileKey` (and optionally `nodeId`) from it.
   - If a CSS selector is provided, note it for step 3.
   - If no Figma URL is given, ask the user for the target Figma file URL.

2. **Load the figma-use skill first**
   - You MUST invoke the `figma:figma-use` skill before calling `use_figma`. This is mandatory.

3. **Get browser context**
   - Call `mcp__claude-in-chrome__tabs_context_mcp` to discover available browser tabs.
   - If a specific CSS selector was requested, use `mcp__claude-in-chrome__javascript_tool` to check the element exists and get its bounding box.
   - Take a screenshot of the current tab with `mcp__claude-in-chrome__computer` (action: screenshot) so you can see what will be captured.
   - Show the screenshot to the user and confirm this is what they want to push.

4. **Capture and push to Figma**
   - Use `mcp__plugin_figma_figma__generate_figma_design` to initiate a capture of the browser page.
     - First call it **without** `outputMode` to get capture options.
     - Then call it with `outputMode: "existingFile"`, passing the `fileKey` (and `nodeId` if provided).
   - Poll with `captureId` every 5 seconds (up to 10 times) until `status` is `"completed"`.

5. **Report result**
   - Tell the user the capture is complete and provide the Figma file link.
   - If it failed, explain the error and suggest the user check that:
     - Figma desktop app is open
     - The Figma MCP plugin is running
     - The target file is accessible

## Notes

- The Figma MCP plugin must be running in the Figma desktop app.
- The Chrome extension (Claude-in-Chrome) must be active.
- `generate_figma_design` works with both `localhost` dev servers and external URLs.
- If the user just wants a new Figma file (no existing URL), use `outputMode: "newFile"` instead.
- For element-level capture: the tool captures full pages, so if the user wants a specific element, take a screenshot of just that region and note it, but the Figma capture will be the full page. Mention this to the user.
