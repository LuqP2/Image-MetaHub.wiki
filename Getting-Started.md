# Getting Started

## 1. Download Image MetaHub

Download the latest desktop build from GitHub Releases:

https://github.com/LuqP2/Image-MetaHub/releases

Install it and open the app.

## 2. Add a folder

Click the folder picker and add one or more folders containing generated media.

Image MetaHub can index:

- Images
- Videos
- Audio files
- Subfolders, if recursive scanning is enabled

The first scan may take a while on large libraries. After that, cached metadata and thumbnails make reopening much faster.

## 3. Wait for indexing

During indexing, Image MetaHub extracts metadata, builds cache entries, and prepares thumbnails.

The app can read metadata from many generators, including Automatic1111, ComfyUI, InvokeAI, Forge, SD.Next, Fooocus, SwarmUI, Draw Things, Midjourney/Niji, Firefly, DreamStudio, DALL-E, and other tools that embed useful metadata.

## 4. Browse your library

Use the main Library view to browse your files.

You can switch between:

- Grid view
- Table/list view
- Smart Library
- Model View
- Node View
- Collections
- ComfyUI Workspace

## 5. Search and filter

You can combine plain search with sidebar filters.

Common filters include:

- Prompt text
- Negative prompt
- Filename
- Model/checkpoint
- LoRA
- Sampler
- Scheduler
- Seed
- Dimensions
- Steps
- CFG
- Tags
- Ratings
- Favorites
- File type
- Generation mode
- Verified telemetry

## 6. Open an image

Click an image to open the viewer.

The viewer can show:

- Full image or media preview
- Prompt and negative prompt
- Normalized generation metadata
- Raw metadata
- Tags, notes, favorites, and ratings
- Lineage/source image information
- Related derived images when available
- Generation actions for A1111 and ComfyUI

## macOS unsigned builds

Current GitHub release builds may not be signed with an Apple Developer ID.

If macOS blocks the app after you move it to Applications, run:

```bash
xattr -dr com.apple.quarantine "/Applications/Image MetaHub.app"
```

Then open the app again.

## Recommended first setup

For the best first experience:

1. Add your main output folder.
2. Enable recursive subfolder scanning if your library is nested.
3. Let the first indexing pass finish.
4. Open Settings and review Library, Viewer, Privacy, and Integrations.
5. If you use ComfyUI, install the MetaHub Save Node.
6. If you use A1111, start it with API enabled.