# ComfyUI Integration

Image MetaHub can integrate with a local ComfyUI instance.

The ComfyUI integration is a Pro feature.

## Recommended setup

1. Run ComfyUI locally.
2. Use the default server URL if applicable:

```text
http://127.0.0.1:8188
```

3. Install the MetaHub Save Node:

https://github.com/LuqP2/ImageMetaHub-ComfyUI-Save

4. Open Image MetaHub.
5. Go to Settings → Integrations.
6. Set your ComfyUI server URL.
7. Test the connection.
8. Optionally save a local launch command so Image MetaHub can start or reopen ComfyUI from the header.

## What the ComfyUI integration can do

Image MetaHub can:

- Read embedded ComfyUI workflows
- Inspect workflow metadata
- Copy workflow JSON
- Generate from existing image metadata
- Use original workflow graphs when executable
- Rebuild simpler workflows from normalized metadata
- Apply model and LoRA overrides
- Handle source image policies for img2img/inpaint-style workflows
- Track progress through WebSocket updates
- Send jobs to the shared generation queue
- Retry, cancel, and clean up jobs from the queue

## Generate with ComfyUI

Basic flow:

1. Open an image with compatible metadata.
2. Click **Generate with ComfyUI**.
3. Choose workflow mode:
   - **Original workflow**
   - **Simple rebuild**
4. Adjust generation parameters.
5. Queue the workflow.
6. Track progress in the generation queue.

Common editable parameters include:

- Prompt
- Negative prompt
- Seed
- Steps
- CFG
- Width
- Height
- Model/checkpoint
- LoRAs
- Sampler
- Scheduler
- Batch size
- Source image policy
- Advanced workflow JSON

## Workflow-native mode

Workflow-native mode uses the original embedded ComfyUI prompt graph when Image MetaHub can safely execute it.

This is best for images with complete workflow metadata.

Use this when you want to reproduce or modify the original graph as closely as possible.

## Simple rebuild mode

Simple rebuild mode uses normalized metadata to construct a simpler generation workflow.

This is useful when:

- The original workflow is missing
- The embedded workflow is not executable
- You only need a basic regeneration
- You want a safer, simpler path from prompt/model parameters

## Visual workflow tools

Image MetaHub includes visual ComfyUI workflow inspection/editing tools.

Depending on the metadata available, you can:

- Inspect nodes visually
- Pan and zoom the workflow
- Edit supported node fields
- Use advanced JSON fallback for edge cases

## Embedded ComfyUI Workspace

Version 0.16.0 adds a dedicated ComfyUI Workspace view.

The workspace includes:

- Embedded ComfyUI browser inside Image MetaHub
- Image context panel
- Image thumbnail navigation
- Image / Metadata / Workflow tabs
- Copy JSON actions
- Generate actions
- Queue access
- Direct external open action
- Integration settings shortcut
- Collapsible and resizable context panel

The workspace is desktop-only because it depends on Electron.

In browser builds, ComfyUI should be opened externally.

## Dragging images into ComfyUI

When available, thumbnails in the ComfyUI Workspace can be dragged into ComfyUI.

This is useful for img2img, inpaint, reference, and workflow-building tasks.

## MetaHub Save Node

For the best ComfyUI experience, install the MetaHub Save Node.

It saves richer metadata than standard ComfyUI outputs and enables better parsing, telemetry, lineage, tags, notes, and workflow recovery.

## Troubleshooting ComfyUI

If Image MetaHub cannot connect:

- Make sure ComfyUI is running.
- Confirm the server URL in Settings → Integrations.
- Check that the URL includes the correct host and port.
- Try opening the same URL in a browser.
- If using the embedded workspace, try opening ComfyUI externally.
- Restart ComfyUI and test the connection again.