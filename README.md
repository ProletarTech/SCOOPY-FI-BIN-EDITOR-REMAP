# Scoopy FI BIN Editor Remap

A browser-based editor for supported Scoopy FI BIN files. The application is a standalone HTML file and requires no server or build step.

## Run locally

Open [Editor bin K25G-611.html](./Editor%20bin%20K25G-611.html) in a modern browser.

## GitHub Pages

The root [index.html](./index.html) redirects to the editor. After the files are pushed to the `main` branch:

1. Open the repository's **Settings**.
2. Select **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select `main` and the `/ (root)` folder, then save.

## BIN files and safety

BIN files are processed locally in the browser and are not uploaded by the application. The repository ignores `*.bin` files; keep stock and modified firmware files out of this public repository.

Use only files compatible with this editor's table layout. Validate any edited file and verify its checksum with the appropriate tools before use.
