# Installation & Setup

Image MetaHub is distributed as a standalone desktop application built on Electron. It does not require a local Python environment or Docker to run.

## System Requirements
* **Windows:** Windows 10 or 11 (64-bit).
* **macOS:** macOS 11 (Big Sur) or later. Apple Silicon (M1/M2/M3) and Intel supported.
* **Linux:** Major distributions (Ubuntu, Fedora, Debian). AppImage provided.
* **Storage:** ~150MB for installation.
* **RAM:** 4GB minimum (8GB recommended for libraries >50,000 images).

## Downloading
Always download the latest version from the official **[GitHub Releases Page](link-to-releases)**.

| OS | File to Download |
| :--- | :--- |
| **Windows** | `Image-MetaHub-Setup-x.x.x.exe` |
| **macOS** | `Image-MetaHub-x.x.x.dmg` (Universal) |
| **Linux** | `Image-MetaHub-x.x.x.AppImage` |

---

## Installation Instructions

### Windows
1. Run the `.exe` installer.
2. The application will install to your local user `AppData` folder and launch automatically.

> **Note on Windows SmartScreen:**
> Since this is an open-source project, the installer may not be digitally signed with a corporate certificate yet. If Windows blocks the installation:
> 1. Click **"More Info"**.
> 2. Click **"Run Anyway"**.

### macOS
1. Open the `.dmg` file.
2. Drag the **Image MetaHub** icon into the **Applications** folder.
3. Eject the disk image and run the app from Launchpad.

> **"App cannot be opened because the developer cannot be verified"**
> Apple restricts software from outside the App Store. To bypass this:
> 1. Go to **System Settings > Privacy & Security**.
> 2. Scroll down to the Security section.
> 3. You will see a message about Image MetaHub. Click **"Open Anyway"**.

### Linux
1. Download the `.AppImage` file.
2. Right-click the file and select **Properties**.
3. Go to the **Permissions** tab and check **"Allow executing file as program"** (or run `chmod +x Image-MetaHub-*.AppImage` in terminal).
4. Double-click to launch.

---

## Initial Configuration

On the first launch, Image MetaHub requires you to define the root location of your image library.

### 1. Select Root Folder
You will be prompted to select a directory. Choose the **parent folder** where you store your AI generations.
* **Example:** If you use Automatic1111, you typically want to select `stable-diffusion-webui/outputs`.
* **Recursive Scanning:** The application scans all subfolders recursively. You do not need to add subdirectories individually.

### 2. Indexing Process
Once the folder is selected, the **Metadata Engine** will begin indexing your files.
* A progress bar will appear at the bottom of the sidebar.
* **Performance:** Indexing speed depends on your disk speed (SSD recommended).
    * *Benchmark:* Approximately 10,000 images per minute on an NVMe SSD.
* You can start browsing immediately, but search filters and "Smart Stacks" will populate gradually as the index builds.

### 3. WebUI Connection (Optional)
If you wish to use the "Send to WebUI" features:
1. Go to **Settings** (Gear icon).
2. Under **Integrations**, enable the toggle for your tool (A1111 or ComfyUI).
3. Ensure the API URL is correct (default: `http://127.0.0.1:7860` for A1111).

> **Important:** For Automatic1111, you must launch the WebUI with the `--api` flag enabled in your command line arguments.

---

## Updating
Image MetaHub checks for updates on startup. When a new version is available, a notification will appear. Download the new installer and run it to overwrite the existing version. Your database and settings will be preserved.